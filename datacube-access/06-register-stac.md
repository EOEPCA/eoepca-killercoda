# Register the metadata in the EOEPCA STAC API

The [Data Access Building Block](https://eoepca.readthedocs.io/projects/data-access/en/latest/) exposes a STAC API. We register the collection and its items, then verify they are queryable.

## Connect to the STAC API

The STAC API is exposed at `http://eoapi.eoepca.local/stac`. We obtain a token with the public `eoapi` client using the OAuth 2.0 device flow (PKCE).

Some definitions for the STAC API

```python

#SCOPE = "roles offline_access"

STAC_ENDPOINT = "http://eoapi.eoepca.local/stac"
CLIENT_ID = "eoapi"

```

{{exec}}

Open the link printed below in a private browser window so Keycloak asks you to sign in again. Enter the code and sign in as `eoepcauser` with password `eoepcapassword`. This account owns the private collection `eoepcauser.s5p-cf-bp`. A search as `eoepcaadmin` returns no items from it.

```python

verifier = secrets.token_urlsafe(64)
challenge = base64.urlsafe_b64encode(
    hashlib.sha256(verifier.encode()).digest()).decode().rstrip("=")

da = requests.post(DEVICE_AUTH_ENDPOINT, data={
    "client_id": CLIENT_ID, "code_challenge": challenge,
    "code_challenge_method": "S256", "scope": SCOPE}, timeout=30).json()
print("Open:", da["verification_uri"])
print("Enter code:", da["user_code"])

```

{{exec}}

Finish authorization.

```python
data = {"grant_type": "urn:ietf:params:oauth:grant-type:device_code",
        "device_code": da["device_code"], "client_id": CLIENT_ID, "code_verifier": verifier}
start = time.time()
while True:
    if time.time() - start > 600:
        raise TimeoutError("Device auth timed out")
    resp = requests.post(TOKEN_ENDPOINT, data=data, timeout=30)
    if resp.ok:
        break
    err = resp.json().get("error")
    if err in ("authorization_pending", "slow_down"):
        time.sleep(da.get("interval", 5) + (5 if err == "slow_down" else 0)); continue
    raise RuntimeError(f"Device flow failed: {err}")

token = resp.json()["access_token"]
print(jwt.decode(token, options={"verify_signature": False}))

```

{{exec}}

## Confirm the collection does not yet exist

Confirm the STAC API is reachable and that our collection id is not yet registered (a `404` is expected).

```python

stac_endpoint = STAC_ENDPOINT

resp = requests.get(f"{stac_endpoint}/collections/{collection_id}",
                    headers={"Authorization": f"Bearer {token}"}, timeout=5, allow_redirects=False)

print("PASS (not yet registered)" if resp.status_code == 404 else f"FAIL ({resp.status_code})", "->", resp.status_code)

print("Existing collections:")
for c in requests.get(f"{stac_endpoint}/collections").json()["collections"]:
    print(" -", c["id"])

print ("Finish existing collections")

```

{{exec}}

## Get the collection

Load the collection from WS.

```python

from botocore.exceptions import NoCredentialsError, ClientError

s3 = boto3.client(
    "s3",
    endpoint_url=s3_endpoint,
    aws_access_key_id=s3_access,
    aws_secret_access_key=s3_secret,
    region_name="us-east-1"
)

local_directory = "/root/s3test"  # base directory

downloaded = 0

try:
    # Check if local directory exists else create it
    os.makedirs(local_directory, exist_ok=True)
    #
    # Lists all objects in bucket
    paginator = s3.get_paginator("list_objects_v2")
    pages = paginator.paginate(Bucket=bucket, Prefix=prefix)
    #
    for page in pages:
        if "Contents" not in page:
            print(f"No data found in bucket '{bucket}' with prefix '{prefix}'")
            break
        #
        for obj in page["Contents"]:
            s3_key = obj["Key"]
            # Create relative and local path
            rel_path = os.path.relpath(s3_key, prefix) if prefix else s3_key
            local_path = os.path.join(local_directory, rel_path)
            #
            # Create local directory
            os.makedirs(os.path.dirname(local_path), exist_ok=True)
            #
            # Load the file
            s3.download_file(bucket, s3_key, local_path)
            downloaded += 1
            print(f"Downloaded: {s3_key} → {local_path} ({downloaded} files)")
            #
    print(f"Successfully downloaded {downloaded} files from 's3://{bucket}/{prefix}' to '{local_directory}'")
    #
except NoCredentialsError:
    print("Error: Login credentials not found")
except ClientError as e:
    print(f"Error during download: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")

catalog = Catalog.from_file(f"{local_directory}/catalog.json")
collection = catalog.get_child(collection_id) 
items = list(collection.get_all_items()) 

print(collection.id)
#print(items[0].collection_id)

#Convert to dict for upload
collection_dict = collection.to_dict()
#print(collection_dict)
items_dict = [item.to_dict() for item in items]

```

{{exec}}

## Register the collection

```python

headers = {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}

resp = requests.post(
    f"{stac_endpoint}/collections",
    headers=headers,
    json=collection_dict,
)

print("Collection registration status:", resp.status_code, "->", "PASS" if resp.status_code == 201 else "FAIL")

```

{{exec}}

Register each item:

```python

items_endpoint = f"{stac_endpoint}/collections/{collection_id}/items"

created = 0

for item in items_dict:
    r = requests.post(items_endpoint, headers=headers, json=item)
    r.raise_for_status()
    created += 1

print(f"Uploaded {created}/{len(items_dict)} items_dict")

```

{{exec}}

## Verify registration

Count the items exposed by the STAC API.

```python

params = {"limit": 250}
total = 0
headers = {"Authorization": f"Bearer {token}"}

try:
    while items_endpoint:
        r = requests.get(items_endpoint, headers=headers, params=params)
        r.raise_for_status()
        body = r.json()
        total += len(body.get("features", []))
        items_endpoint = next((ln["href"] for ln in body.get("links", []) if ln["rel"] == "next"), None)
        params = {}
    print(f"Total items exposed by STAC API: {total}")
except requests.exceptions.HTTPError as err:
    print(f"HTTP Error: {err}")
    print(f"Server response (check if expired): {r.text}")

```

{{exec}}

**Checkpoint:** the collection and all items are registered in the EOEPCA STAC API and queryable. In the next step we load and process the registered data.

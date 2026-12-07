# Access and process the registered data

Now the data is served by the EOEPCA STAC API. We query the registered collection and use odc-stac to load it into an xarray dataset, then build monthly cloud-fraction medians.

## Query the registered collection

Query the EOEPCA STAC API with the same bounding box and date range as the external query, reusing the token from the previous step.

```python

os.environ["REQUESTS_CA_BUNDLE"] = certifi.where()
os.environ["CURL_CA_BUNDLE"] = certifi.where()

headers = {"Authorization": f"Bearer {token}"}
catalog = Client.open(stac_endpoint, headers=headers)

bbox = [-10.0, 35.0, 30.0, 70.0]  # Europe
date_time = "2023-08-01T00:00:00Z/2023-12-31T23:59:59Z"

search = catalog.search(
    collections=[collection_id],
    bbox=bbox,
    datetime=date_time,
    limit=400  
)

items = list(search.items())
print(f"Query returned {len(items)} items from the EOEPCA STAC API")

```

{{exec}}

## Load and process the data

Load the registered items with odc-stac and compute a monthly median of the cloud fraction.

```python

bbox = [-10.0, 35.0, 30.0, 70.0]

ds = stac_load(
    items,
    bands=["cf"],
    crs="EPSG:4326",
    resolution=0.1,
    bbox=bbox,
    chunks={"time": 1},
)
monthly_mean_cf = ds["cf"].groupby("time.month").median(dim="time")
print(monthly_mean_cf)

```

{{exec}}

Plot the monthly cloud fractions to confirm the data is usable.

```python
# Characters represent increasing cloud fraction
levels = " O0@"

def print_heatmap(data, width=60, height=20):
    # Sample the data down to fit a terminal
    rows = np.linspace(0, data.shape[0] - 1, height).astype(int)
    cols = np.linspace(0, data.shape[1] - 1, width).astype(int)
    small = data[np.ix_(rows, cols)]
    #
    for row in small:
        line = ""
        for value in row:
            if np.isnan(value):
                line += " "
            else:
                index = int(np.clip(value, 0, 1) * (len(levels) - 1))
                line += levels[index]
        print(line)

for month in monthly_mean_cf.month.values:
    print(f"\nCloud fraction — month {month}")
    print_heatmap(monthly_mean_cf.sel(month=month).values)

print("\nLegend:")
print(f"no clouds: {levels[0]}")
print(f"low clouds: {levels[1]}")
print(f"med clouds: {levels[2]}")
print(f"high clouds: {levels[3]}")

```

{{exec}}

**Checkpoint:** the registered cloud-fraction data is loaded through the EOEPCA STAC API with odc-stac, reduced to monthly medians and visualised. This confirms the whole end-to-end workflow — external catalogue, STAC best practices, Workspace storage, STAC registration and data access — works together.

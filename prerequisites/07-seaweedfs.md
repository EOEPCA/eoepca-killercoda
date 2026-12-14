As said before, EOEPCA requires an S3 Compatible Object storage. If you do not have this from the cloud provider, EOEPCA recomments to deploy it internally in the cluster and uses[ SeaweedFS](https://github.com/seaweedfs/seaweedfs) for this.

SeaweedFS is an object storage system that’s compatible with the Amazon S3 API and parts of Amazon's IAM API. In EOEPCA, SeaweedFS can serve as the object storage backend for various services. There is also a possibility to configure an alternative S3-compatible object storage solution instead of SeaweedFS e.g. use an external S3 storage provided by the cloud platform.

Note that in this step and in the IAM and Workspace tutorials we will be deploying SeaweedFS Operator into our Kubernetes cluster following the instructions from the EOEPCA Deployment Guide. In most other tutorials a local fast-to-start one-process SeaweedFS server, external to the cluster, will be preinstalled as a prerequisite and used instead.

As usual, we will use scripts provided with the EOEPCA Deployment Guide:
```
cd /deployment-guide/scripts/seaweedfs
```{{exec}}

First, we check the prerequisites. At this point all of them should be met:
```
bash check-prerequisites.sh
```{{exec}}

Now we configure a SeaweedFS instance using the operator's custom resources, including creating two test users with random passwords:
```
echo 'yes' | bash configure-seaweedfs.sh
```{{exec}}

We add the repository:
```
helm repo add seaweedfs-operator https://seaweedfs.github.io/seaweedfs-operator/
helm repo update seaweedfs-operator
```{{exec}}

And deploy the operator into our Kubernetes cluster:
```
helm upgrade -i seaweedfs-operator seaweedfs-operator/seaweedfs-operator \
  --version 0.2.2 \
  --namespace seaweedfs \
  --create-namespace
```{{exec}}

Create the SeaweedFS instance, ingresses and test users:

```bash
kubectl -n seaweedfs apply -f generated-values.yaml
```{{exec}}

We wait until the all pods in the `seaweedfs`{{}} namespace are ready:
```
kubectl --namespace seaweedfs wait pod --all --timeout=10m --for=condition=Ready
```{{exec}}

---

Obtain the generated credentials

```
export AWS_ACCESS_KEY_ID=$(kubectl get secret -n seaweedfs s3-admin-key -o jsonpath='{.data.accessKey}' | base64 -d) 
export AWS_SECRET_ACCESS_KEY=$(kubectl get secret -n seaweedfs s3-admin-key -o jsonpath='{.data.secretKey}' | base64 -d) 
```{{exec}}

install an S3 client

```
apt-get install pipx -y
pipx install awscli
PATH=$PATH:/root/.local/bin
```{{exec}}

and create a test bucket and upload a file

```
aws s3 --endpoint http://s3.eoepca.local/ --no-verify-ssl mb s3://test-bucket
echo 'test' > test-file
aws s3 --endpoint http://s3.eoepca.local/ --no-verify-ssl cp test-file s3://test-bucket/
aws s3 --endpoint http://s3.eoepca.local/ --no-verify-ssl ls s3://test-bucket/
```{{exec}}

This user also has AWS IAM API access

```
aws iam --endpoint https://s3.eoepca.local/ --region none --no-verify-ssl create-user --user-name test-user
aws iam --endpoint https://s3.eoepca.local/ --region none --no-verify-ssl list-users
aws iam --endpoint https://s3.eoepca.local/ --region none --no-verify-ssl create-access-key --user-name test-user
```{{exec}}

and STS API access

```
aws sts --endpoint https://s3.eoepca.local/ --region none --no-verify-ssl get-caller-identity
aws sts --endpoint https://s3.eoepca.local/ --region none --no-verify-ssl get-federation-token --name federated-user --duration-seconds 3600
```{{exec}}


You can also use [the SeaweedFS admin UI]({{TRAFFIC_HOST1_91}}) with the username 'admin' and the password printed by:

```
. ~/.eoepca/state
echo Admin password: $SEAWEEDFS_ADMIN_USER_PASSWORD
```{{exec}}

Finally, we can validate the Kubernetes resources and HTTP endpoints with the provided `validation.sh`{{}} script.

```
bash validation.sh
```{{exec}}

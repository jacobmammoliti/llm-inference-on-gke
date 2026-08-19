# Running llama.cpp on GKE Autopilot with NVIDIA GPUs

This document shows how to deploy llama.cpp on GKE Autopilot to run Gemma 4.

The resulting product is llama.cpp serving a Gemma 4 model on GKE leveraging NVIDIA GPUs. 

TODO:
  - Add Gateway API in front of llama.cpp UI and API
  - Support multiple replicas

## GKE Cluster Setup

Initalize some environment variables for values that are used throughout this guide.

```bash
export PROJECT_ID=$(gcloud config get-value project)
export REGION=us-east1
export CLUSTER_NAME=llamacpp-autopilot
```

Ensure the necessary APIs are enabled in the project:

```bash
gcloud services enable container.googleapis.com
```

Create the GKE autopilot cluster:

```bash
gcloud container clusters create-auto ${CLUSTER_NAME} \
  --project=${PROJECT_ID} \
  --region=${REGION} \
  --release-channel=regular
```

Once the cluster is deployed and ready, retrieve the credentials:

```bash
gcloud container clusters get-credentials ${CLUSTER_NAME} \
  --region=${REGION}
```

> Note: Later on when we request GPU nodes via the Kubernetes deployment, GKE autopilot will automatically provision them.

## Create a Cloud Storage Bucket

Create a dedicated Cloud Storage bucket to store the model:

```bash
export GCS_BUCKET=${PROJECT_ID}-llamacpp-models

gcloud storage buckets create gs://${GCS_BUCKET} \
  --location=${REGION} \
  --uniform-bucket-level-access \
  --enable-hierarchical-namespace
```

## Configure Workload Identity Federation for GKE

There are two service accounts required:

1. For the Kubernetes job that will be responsible for copying the model from Hugging Face to a Cloud Storage bucket. It will need `roles/storage.objectUser`.

2. For the llama.cpp Kubernetes deployment. It will need `roles/storage.objectViewer` to mount the model from the bucket to the pod via the Cloud Storage FUSE CSI driver.

```bash
export K8S_NAMESPACE=llamacpp
export K8S_KSA_MODEL_COPY_JOB=model-copy-job-sa
export K8S_KSA_LLAMACPP=llamacpp-sa
export PROJECT_NUMBER=$(gcloud projects describe ${PROJECT_ID} --format='value(projectNumber)')

# Create a dedicated Kubernetes namespace for the llamacpp workloads
kubectl create namespace ${K8S_NAMESPACE}

# Create both Kubernetes service accounts (KSAs)
kubectl create serviceaccount ${K8S_KSA_MODEL_COPY_JOB} \
  --namespace=${K8S_NAMESPACE}

kubectl create serviceaccount ${K8S_KSA_LLAMACPP} \
  --namespace=${K8S_NAMESPACE}

# Grant the KSAs the necessary permissions
gcloud storage buckets add-iam-policy-binding gs://${GCS_BUCKET} \
    --member="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${PROJECT_ID}.svc.id.goog/subject/ns/${K8S_NAMESPACE}/sa/${K8S_KSA_MODEL_COPY_JOB}" \
    --role="roles/storage.objectUser"

gcloud storage buckets add-iam-policy-binding gs://${GCS_BUCKET} \
    --member="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${PROJECT_ID}.svc.id.goog/subject/ns/${K8S_NAMESPACE}/sa/${K8S_KSA_LLAMACPP}" \
    --role="roles/storage.objectViewer"
```

## Storing the Model

A quantized GGUF version of Gemma 4 can be pulled from Hugging Face. GGUF is llama.cpp's native model file format — a single self-contained binary that bundles the quantized weights, tokenizer, and metadata, letting llama-server load a model without any external config or conversion step.

The following Kubernetes job can be run to copy the model from Hugging Face to a Cloud Storage bucket.

```bash
export HF_REPO=unsloth/gemma-4-26B-A4B-it-GGUF
export HF_FILE=gemma-4-26B-A4B-it-UD-Q4_K_XL.gguf

# Leverage envsubst to dynamically populate the bucket name, service account, and Hugging Face settings
# and deploy the job to copy the model to the Cloud Storage bucket
envsubst < download-model-job.yaml | kubectl apply -f -
```

This will take some time since this model is ~17GB. Check the status of the job with:

```bash
kubectl get jobs --namespace llamacpp
```

Once the job is completed, confirm the model exists in the bucket:

```bash
gcloud storage ls gs://${GCS_BUCKET}/
```

## Deploying llama.cpp

The deployment runs the `ghcr.io/ggml-org/llama.cpp:server-cuda` image as a single-replica `llama-server` pod, serving the Gemma GGUF model mounted read-only from the GCS bucket via the [GCSFuse CSI driver](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cloud-storage-fuse-csi-driver). GPU scheduling is requested by pinning the pod to an `nvidia-l4` node via `nodeSelector` (`cloud.google.com/gke-accelerator=nvidia-l4`, count `1`) and by reserving `nvidia.com/gpu: "1"` in the container's resource requests and limits, which triggers Autopilot to provision a GPU node.

Deploy the llama.cpp workload with the deployment:

```bash
# Leverage envsubst again to dynamically populate the required variables
envsubst < llama-cpp-deployment.yaml | kubectl apply -f -

# Create a ClusterIP service
kubectl apply -f llama-cpp-service.yaml
```

It will take some time for the workload to come up since auto pilot will need to deploy the GPU node. Once it gets deployed, the pod will get scheduled on the that new node.

Confirm the pod is running:

```bash
kubectl get pods --namespace llamacpp
```

The output should be similar to the following:

```bash
NAME                               READY   STATUS      RESTARTS   AGE
download-gemma-model-49rgv         0/1     Completed   0          55m
llamacpp-server-57bcf74fb4-8972l   2/2     Running     0          20m
```

To view the UI, run a port-forward until a gateway is put infront of it:

```bash
kubectl port-forward svc/llamacpp-server -n llamacpp 8080:8080
```
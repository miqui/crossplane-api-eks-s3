# Crossplane Composition: REST API on EKS + S3

> Original project input: `crossplane+api+eks+s3`
>
> Repository slug: `crossplane-api-eks-s3`

This repository contains a Crossplane composite API and composition for provisioning AWS resources for a REST API-oriented platform stack.

The implementation in this repo is YAML-only and consists of:
- one AWS provider package install
- one composition function install
- one AWS `ProviderConfig`
- one `CompositeResourceDefinition`
- one pipeline-mode `Composition`
- one example `RestAPI` claim

## Architecture

```text
RestAPI Claim (namespace-scoped)
  └── XRestAPI (cluster-scoped XR)
        └── Composition: restapi-on-eks-with-s3
              ├── VPC
              ├── Subnet A
              ├── Subnet B
              ├── IAM Role: EKS Cluster Role
              │     └── RolePolicyAttachment: AmazonEKSClusterPolicy
              ├── EKS Cluster
              ├── IAM Role: EKS NodeGroup Role
              │     ├── RolePolicyAttachment: AmazonEKSWorkerNodePolicy
              │     ├── RolePolicyAttachment: AmazonEKS_CNI_Policy
              │     └── RolePolicyAttachment: AmazonEC2ContainerRegistryReadOnly
              ├── EKS NodeGroup
              ├── S3 Bucket
              ├── IAM Role: IRSA Role
              ├── IAM Policy: S3 Write Policy
              └── RolePolicyAttachment: IRSA Role ↔ S3 Write Policy
```

## Files

| File | Purpose |
|---|---|
| `providers.yaml` | Installs `crossplane-contrib/provider-aws` and `function-patch-and-transform` |
| `provider-config.yaml` | Defines the AWS `ProviderConfig` using credentials from `crossplane-system/aws-creds` |
| `xrd.yaml` | Defines the `XRestAPI` composite resource and `RestAPI` claim |
| `composition.yaml` | Defines the pipeline-mode composition and rendered managed resources |
| `claim.yaml` | Example namespaced claim |

## Current Implementation Details

### Installed packages

`providers.yaml` installs:
- `xpkg.crossplane.io/crossplane-contrib/provider-aws:v0.58.0`
- `xpkg.crossplane.io/crossplane-contrib/function-patch-and-transform:v0.8.2`

### XRD surface

The `RestAPI` claim currently exposes these parameters:

| Parameter | Default | Description |
|---|---|---|
| `appName` | required | Base name prefix for generated resources |
| `region` | `us-east-1` | AWS region |
| `namespace` | `default` | Workload namespace value used by the claim and referenced by the IRSA guidance |
| `nodeCount` | `2` | Desired, min, and max node group size |
| `nodeSize` | `t3.medium` | Node group EC2 instance type |
| `s3BucketNameSuffix` | `data` | Suffix appended to the generated bucket name |

The XRD currently publishes these connection keys:
- `clusterName`
- `bucketName`
- `serviceAccountRoleArn`

### Managed resources rendered by the Composition

The composition currently renders 15 managed resources:

1. `ec2.aws.crossplane.io/v1beta1` `VPC`
2. `ec2.aws.crossplane.io/v1beta1` `Subnet` (`subnet-a`)
3. `ec2.aws.crossplane.io/v1beta1` `Subnet` (`subnet-b`)
4. `iam.aws.crossplane.io/v1beta1` `Role` (`eks-cluster-role`)
5. `iam.aws.crossplane.io/v1beta1` `RolePolicyAttachment` (`eks-cluster-role-policy`)
6. `eks.aws.crossplane.io/v1beta1` `Cluster`
7. `iam.aws.crossplane.io/v1beta1` `Role` (`eks-node-role`)
8. `iam.aws.crossplane.io/v1beta1` `RolePolicyAttachment` (`eks-node-role-worker-policy`)
9. `iam.aws.crossplane.io/v1beta1` `RolePolicyAttachment` (`eks-node-role-cni-policy`)
10. `iam.aws.crossplane.io/v1beta1` `RolePolicyAttachment` (`eks-node-role-ecr-policy`)
11. `eks.aws.crossplane.io/v1alpha1` `NodeGroup`
12. `s3.aws.crossplane.io/v1beta1` `Bucket`
13. `iam.aws.crossplane.io/v1beta1` `Role` (`irsa-role`)
14. `iam.aws.crossplane.io/v1beta1` `Policy` (`s3-write-policy`)
15. `iam.aws.crossplane.io/v1beta1` `RolePolicyAttachment` (`irsa-role-s3-policy-attachment`)

## Resource Behavior in the Current YAML

Based on the current manifests:

- VPC CIDR is fixed to `10.0.0.0/16`
- Subnet CIDRs are fixed to `10.0.1.0/24` and `10.0.2.0/24`
- Subnet availability zones are derived from `region` as `<region>a` and `<region>b`
- EKS cluster version is fixed to `1.29`
- Node group disk size is fixed to `20`
- Node group desired, min, and max sizes are all set from `nodeCount`
- S3 bucket versioning is enabled
- S3 bucket server-side encryption is configured for `AES256`
- S3 bucket external name is currently derived as `<appName>-<s3BucketNameSuffix>`
- The S3 write policy document is also built from `<appName>-<s3BucketNameSuffix>`
- The IRSA role trust policy contains unresolved placeholders that must be edited manually before use

## Prerequisites

1. Crossplane is installed in the target Kubernetes cluster.
2. A secret named `aws-creds` exists in the `crossplane-system` namespace.
3. The AWS provider is allowed to use that secret through the `ProviderConfig` in `provider-config.yaml`.

Example secret creation:

```bash
kubectl create secret generic aws-creds \
  -n crossplane-system \
  --from-file=creds=~/.aws/credentials
```

## Apply Order

```bash
# 1. Install provider and composition function
kubectl apply -f providers.yaml

# 2. Wait for packages to become healthy
kubectl get providers
kubectl get functions

# 3. Create provider config
kubectl apply -f provider-config.yaml

# 4. Register the composite API
kubectl apply -f xrd.yaml

# 5. Install the composition
kubectl apply -f composition.yaml

# 6. Create the example claim
kubectl create namespace team-a
kubectl apply -f claim.yaml
```

## Example Claim

The included claim is:

```yaml
apiVersion: platform.example.org/v1alpha1
kind: RestAPI
metadata:
  name: my-rest-api
  namespace: team-a
spec:
  compositionRef:
    name: restapi-on-eks-with-s3
  writeConnectionSecretToRef:
    name: my-rest-api-conn
  parameters:
    appName: my-rest-api
    region: us-east-1
    namespace: team-a
    nodeCount: 2
    nodeSize: t3.medium
    s3BucketNameSuffix: data
```

## IRSA Placeholder Requirement

The `irsa-role` resource in `composition.yaml` contains placeholder values inside `assumeRolePolicyDocument`:

- `<ACCOUNT_ID>`
- `<REGION>`
- `<OIDC_ID>`
- `<NAMESPACE>`
- `<APP_NAME>`

Those values are not resolved by the current composition and must be updated manually.

Example command to inspect the EKS OIDC issuer after cluster creation:

```bash
aws eks describe-cluster --name my-rest-api-eks-cluster \
  --query "cluster.identity.oidc.issuer" --output text
```

## ServiceAccount Annotation Example

If the IRSA role is corrected and the composite publishes `status.serviceAccountRoleArn`, a workload ServiceAccount would look like this:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-rest-api-sa
  namespace: team-a
  annotations:
    eks.amazonaws.com/role-arn: <value from status.serviceAccountRoleArn>
```

## Repository Layout

```text
.
├── claim.yaml
├── composition.yaml
├── provider-config.yaml
├── providers.yaml
├── README.md
└── xrd.yaml
```

## Notes

- The published repository name uses a GitHub-safe slug: `crossplane-api-eks-s3`.
- `providers.yaml` is a multi-document YAML file.
- The manifests in this repository use the classic `crossplane-contrib/provider-aws` API group family present in the YAML.
- This README describes the current checked-in YAML and avoids assuming additional behavior beyond what is explicitly present in the manifests.

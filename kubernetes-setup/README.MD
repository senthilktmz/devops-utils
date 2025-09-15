## Kubernetes Cluster Sample Setup Instructions

---

### AWS
1) Setup your aws cli (aws)  for your account
2) Setup kubectl from cli using
```bash 
   aws eks update-kubeconfig --region <region-name> --name <cluster-name>
```   
3) Copy terraform.tfvars.example as terraform.tfvars and edit the values you need
4) Run the following terraform / tofu commands
```bash
   tofu init
   tofu validate
   tofu plan
   tofu apply
```
5) After using the cluster to Delete / Destroy the cluster
 
```bash
tofu destroy
```
--- 

### Azure
1) Setup your Azure cli (az) for your account
2) Setup kubectl from cli using
```bash
   az aks get-credentials --resource-group <resource-group-name> --name <cluster-name>
```
3) Copy terraform.tfvars.example as terraform.tfvars and edit the values you need
4) Run the following terraform / tofu commands
```bash
   tofu init
   tofu validate
   tofu plan
   tofu apply
```
5) After using the cluster to Delete / Destroy the cluster

```bash
tofu destroy
```
--- 

### GCP
1) Setup your GCP cli (gcloud) for your account
2) Setup kubectl from cli using
```bash
   gcloud container clusters get-credentials <cluster-name> --region asia-south1 --project <project-name>
```   
3) Copy terraform.tfvars.example as terraform.tfvars and edit the values you need
4) Run the following terraform / tofu commands
```bash
   tofu init
   tofu validate
   tofu plan
   tofu apply
```
5) After using the cluster to Delete / Destroy the cluster

```bash
tofu destroy
```
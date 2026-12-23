### Usage

#### Please paste below code 

```

module "cluster" {
  source  = "baltrano/cluster/ecs"
  version = "0.0.1"
  name    = "cluster_name"
  containerInsights = "enabled"
}
```
#### Please run the folowing commands 
```
terraform init 
terraform apply-approve 
```
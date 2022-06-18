# Terraform

Allows you to manage infrastructure via state file. This state file can be configured to live locally, an S3 bucket, or via your provider's storage system. Advanced usage includes using Terraform CDK to deploy infrastructure in a majority of programming languages, using tools like [Atlantis](https://runatlantis.io) for PR automation, and using tools like [Terratest](https://terratest.gruntwork.io/) for infrastructure testing. Can be used as part of CICD workflow to deploy updates via Packer and auto scaling groups, for example, or even deploy and manage Kubernetes Infrastructure. 

# Ansible 

# Chef/Puppet 

# Dockerfile 

# ArgoCD

Allows you to manage Kubernetes deployments via a user friendly GUI, or/and Kubernetes argoproj.io/v1alpha1 Application objects through YAML. The end result is an incredibly nice diagram detailing whether the deployment is successful (green) or not (red) or out of sync with the GitHub repo (yellow). Deployment patterns include apps, [App of Apps](https://opensource.com/article/21/7/automating-argo-cd) and [ApplicationSet](https://argocd-applicationset.readthedocs.io/en/stable/), which is a CRD that includes benefits like "the ability to use a single Kubernetes manifest to target multiple Kubernetes clusters with Argo CD," among many other benefits listed in the docs page. 
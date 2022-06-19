# Terraform

Allows you to manage infrastructure via state file. This state file can be configured to live locally, an S3 bucket, or via your provider's storage system. Advanced usage includes using Terraform CDK to deploy infrastructure in a majority of programming languages, using tools like [Atlantis](https://runatlantis.io) for PR automation, and using tools like [Terratest](https://terratest.gruntwork.io/) for infrastructure testing. Can be used as part of CICD workflow to deploy updates via Packer and auto scaling groups, for example, or even deploy and manage Kubernetes Infrastructure. 

# Ansible 

Primarily based on "push" model of CICD, however, [ansible-pull](https://docs.ansible.com/ansible/latest/cli/ansible-pull.html) is a thing that can enable it to act more like Chef/Puppet/etc. [Molecule](https://molecule.readthedocs.io/en/latest/) allows for testing of ansible roles and playbooks alike. Note that while Ansible is perfectly capable of performing resource creation in various cloud providers using core modules like ec2 module, it is not recommended as Ansible's primary use case is **CONFIG MANAGEMENT**. If you create cloud resources through Ansible YOU are responsible for managing resource dependencies and creating dependency graphs, which can get very messy very quickly. It is highly recommended to only use Ansible as part of, say, a [Packer](https://packer.io) deployment for generating an AMI to use as part of an auto scale launch configuration, for example.  

# Chef/Puppet 

# Dockerfile 

The most common components of a Dockerfile are the following: 

* FROM
* ARG
* EXPOSE
* ENTRYPOINT 
* CMD

An example of a Dockerfile I've used for a personal project can be found [here in the official ExperiencedDevops mono repo.](https://github.com/autotune/experienceddevops/blob/main/digitalocean/terraform/pritunl-k8s-tf-do/pritunl/Dockerfile)  

# Argo CD

Allows you to manage Kubernetes deployments via a user friendly GUI, or/and Kubernetes argoproj.io/v1alpha1 Application objects through YAML. The end result is an incredibly nice diagram detailing whether the deployment is successful (green) or not (red) or out of sync with the GitHub repo (yellow). Deployment patterns include apps, [App of Apps](https://opensource.com/article/21/7/automating-argo-cd) and [ApplicationSet](https://argocd-applicationset.readthedocs.io/en/stable/), which is a CRD that includes benefits like "the ability to use a single Kubernetes manifest to target multiple Kubernetes clusters with Argo CD," among many other benefits listed in the docs page. 
# Deployment Guidelines

This documentation  is about deployment. I provided you resources to getting started with deployement using [Terraform](https://www.ibm.com/fr-fr/topics/terraform) and [Ansible](https://www.redhat.com/fr/technologies/management/ansible/what-is-ansible). Please let's keep in mind that if you already started the deployment or have your your way to do you can go ahead. 

To keep in mind:
- Deploy on GCP*
- Deploy the two Databases* `GCP Services: Compute Engine | GKE`
- Deploy the API(Bonus) `GCP Services: Compute Engine | Cloud Run | App Engine`
- Deploy the frontend(not mandatory and can be a Bonus) `GCP Services: Compute Engine | Cloud Run | App Engine`
- Clear and relevant Deployment Doc in Markdown, in the repo*
> This should at least contains the URIs to connect to your databases.

So how you deploy depends on you. You can follow:
- Follow the way I'm providing in the GoCod repo 
- Not follow this way
- Follow this way but optimize or improve it
> Example: Using [Pulumi](https://www.pulumi.com/) with Python instead of Terraform, install directly with [startup scripts](https://cloud.google.com/compute/docs/instances/startup-scripts/linux), etc...


### Get latest updates about deployment
Make sure you already applied what is needed to pull lates updates
### Get the IaC(Infrastructure as Code) resources

```bash
git fetch gocod main
git checkout FETCH_HEAD -- .devcontainer/ infra/
```
> You'll have to reopen the Dev Container, as the installations of Terraform and Ansible has been added.
Check if you have the right data using the command:
```bash
tree infra/
```
The results should look like this:
```bash
.
├── README.md
├── ansible/
├── init-deploy.sh
└── terraform/
```
#### Follow the README.md documentation for deployment with Terraform and Ansible.
:warning: I remind you that if you already have a way or think you have a better one, you can use it.
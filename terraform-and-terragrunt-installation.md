# Local development
You need to install terraform and terragrunt on your machine for local development

# macos
## terraform
```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```
```bash
# check the version
terraform -version 
```
source:
* [https://developer.hashicorp.com/terraform/install](https://developer.hashicorp.com/terraform/install)

## terragrunt

```bash
brew install terragrunt
```
```bash
#version check
terragrunt --version
```

source
* [https://terragrunt.gruntwork.io/docs/getting-started/install/](https://terragrunt.gruntwork.io/docs/getting-started/install/)


# ubuntu

## terraform

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```
```bash
# check the version
terraform -version 
```
source:
* [https://developer.hashicorp.com/terraform/install](https://developer.hashicorp.com/terraform/install)

## terragrunt

```bash
wget -qO /tmp/terragrunt https://github.com/gruntwork-io/terragrunt/releases/download/v0.57.0/terragrunt_linux_amd64
sudo chmod +x /tmp/terragrunt
sudo mv /tmp/terragrunt /usr/local/bin/terragrunt
```

```bash
version check
terragrunt --version 
```

source
* [https://terragrunt.gruntwork.io/docs/getting-started/supported-versions/](https://terragrunt.gruntwork.io/docs/getting-started/supported-versions/)
* [@riimoonriimoon/terragrunt-installation-and-usage-guide](https://medium.com/@riimoonriimoon/terragrunt-installation-and-usage-guide-e28fa610cba5)
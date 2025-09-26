- Terraform/versions.tf
  - Declares required Terraform version and provider plugins (azurerm, random, tls).
  - Configures the Azure provider features.

- Terraform/variables.tf
  - Defines all input variables, defaults and validations (region, VM sizes, scaling thresholds, networking, toggles, tags).

- Terraform/main.tf
  - Core infrastructure:
    - random_id and tls_private_key: generate unique name suffix and SSH keys.
    - azurerm_resource_group, virtual_network, subnet: networking and resource grouping.
    - azurerm_network_security_group + association: NSG with rules for HTTP/HTTPS/SSH.
    - azurerm_public_ip, azurerm_lb, backend pool, probe, lb rule: public IP and Azure Load Balancer configuration.
    - local_file (cloud-init) + cloud_init_data: bootstrap script that installs nginx and serves a simple page.
    - azurerm_linux_virtual_machine_scale_set: VM Scale Set using the cloud-init, SSH key auth, and registered with the LB.
    - azurerm_monitor_autoscale_setting: autoscale profile using CPU metrics (scale-in/out rules and cooldown).
    - azurerm_application_insights (optional) and azurerm_monitor_metric_alert (optional) for monitoring and alerts.

- Terraform/outputs.tf
  - Exposes useful values after apply: RG, LB public IP/FQDN/URL, VMSS id/name/instance count, VNet/Subnet/NSG ids, App Insights keys (sensitive), SSH keys (sensitive), scaling and probe summaries, and a deployment summary.

## Architecture (one-liner)
- Stateless web servers (VMSS) bootstrapped with cloud-init → registered behind an Azure Load Balancer → autoscaling driven by Azure Monitor CPU metrics; optional Application Insights and alerts for observability.

## Useful commands
- terraform init
- terraform plan -out plan.tfplan
- terraform apply "plan.tfplan"
- terraform destroy

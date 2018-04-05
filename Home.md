Welcome to the IBM Cloud Private CE on Linux Containers!!!

* [Tips on getting started with LXD on your Linux Host](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/Getting-started-with-LXD-on-your-Linux-Host-(Ubuntu))
* [1.0 Create Base Linux Container image for IBM Cloud Private-CE nodes with Hashicorp Packer](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/1.0-Create-Base-Linux-Container-Image-For-IBM-Cloud-Private-with-Hashicorp-Packer)
* [2.0 Create Linux Container cluster and start IBM Cloud Private-CE install with Terraform](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/2.0-Create-LXD-Cluster-and-ICP-install-with-Terraform)
* [3.0 Manual Install and uninstall process for IBM Cloud Private-CE on Linux Container cluster](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/3.0-ICP-CE-install-and-uninstall-process-on-LXD-cluster)
* [4.0 Setup Helm for IBM Cloud Private](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/4.0-Setting-up-Helm-for-IBM-Cloud-Private)
* [5.0 Setup NFS volume as PersistentVolume (PV) on IBM Cloud Private](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/5.0-Setup--NFS-volume-as-PersistentVolume-(PV)-on-IBM-Cloud-Private)
* [6.0 Installing Cloud Automation Manager Community Edition Online](https://www.ibm.com/support/knowledgecenter/SS2L37_2.1.0.2/cam_install_CE.html)

[View Screenshots](https://github.com/HSBawa/icp-ce-on-linux-containers/tree/master/docs/screenshots)


Helpful Scripts:
* [lxd_pre-reqs_check.sh](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/lxd_pre-reqs_check.sh) 
  * Checks if needed software is installed on host system
* [install-w-terra.sh](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/install-w-terra.sh)
  * Initiates terraform scripts for cluster creation and icp install process
  * ![ICP 2.1.0.2 Successful Install - 1](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/2.1.0.2/icp-2102-successful-install.png)
  * ![ICP 2.1.0.2 Successful Install - 2](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/2.1.0.2/icp-2102-successful-install-2.png)
* [terra-clean.sh](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/terra-clean.sh)
  * Deletes current terraform state data in that folder
* [icp-login-2.1.0.2-ce.sh](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/icp-login-2.1.0.2-ce.sh) 
  * This is an example file. Actual file is auto-generated on successful install to simplify and automate ICP login process. 
  * Pre-Requisite: [kubectl](https://v1-9.docs.kubernetes.io/docs/tasks/tools/install-kubectl/) (v1.8.3+ for ICP 2.1.0.1, 1.9.1+ for ICP 2.1.0.2), [IBM Cloud CLI](https://console.bluemix.net/docs/cli/reference/bluemix_cli/download_cli.html#download_install) and [ICP plugin](https://www.ibm.com/support/knowledgecenter/en/SSBS6K_2.1.0.2/manage_cluster/install_cli.html) installed.
  * ![ICP 2.1.0.2 Login Script](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/2.1.0.2/icp-login-script-example.png)
* [running_processes.sh](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/running_process.sh)
  * Checks if all pods (by count) are up and running on master node
* [destroy-cluster-manual.sh](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/destroy-cluster-manual.sh)
  * If for any reason, terraform is not able to destroy Linux container cluster, use this script to do so manually and clean up the configuration. 
  * If env_prefix, network or node name are changed, update script accordingly.
* [Pull and Tar ICP-CE docker images manually](https://github.com/HSBawa/icp-ce-on-linux-containers/tree/master/icp-docker-img-scripts)
  * These scripts can help retrieve all key ICP-CE Docker images and create tar archives. Images can also be added to private Docker registry for internal access.
  * To use tar archives or private registry, update [terraform.tfvars](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/terraform.tfvars) accordingly or disable them (default) to pull directly from ibmcom during install process. 


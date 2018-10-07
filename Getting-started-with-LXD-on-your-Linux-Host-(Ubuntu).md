**Helpful LXD Reference for getting started:**
- [Linux Containers tutorial by Stéphane Graber](https://stgraber.org/2016/03/15/lxd-2-0-installing-and-configuring-lxd-212/). 

**Setting up LXD:**
- sudo apt install lxd lxd-client thin-provisioning-tools 
- cd ${git-folder}/icp-ce-on-linux-containers
- Review [lxd-init-preseed-lvm-default.yaml](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/util-scripts/lxd-setup/init-pre-seed/lxd-init-preseed-lvm-default.yaml) and update configuration as needed. 
 - Run 'sudo cat [./util-scripts/lxd-setup/init-pre-seed/lxd-init-preseed-lvm-default.yaml](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/util-scripts/lxd-setup/init-pre-seed/lxd-init-preseed-lvm-default.yaml) | lxd init --preseed' 
- Verify LXD init: 
  - lxc storage list (shows storage named default) [screenshot](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/3.1.0/console/lxc-commands-example.jpg)
  - lxc network list (shows network name lxdbr0) [screenshot](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/3.1.0/console/lxc-commands-example.jpg)
  - lxc profile list (shows profile name default) [screenshot](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/3.1.0/console/lxc-commands-example.jpg)


**Create LXD Cluster and Install ICP:**
  - Once LXD is initialized correctly(pre-requisite), follow documentation [Step 1](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/1.0-Create-Base-Linux-Container-Image-For-IBM-Cloud-Private-with-Hashicorp-Packer) and [Step 2](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/2.0-Create-LXD-Cluster-and-ICP-install-with-Terraform).
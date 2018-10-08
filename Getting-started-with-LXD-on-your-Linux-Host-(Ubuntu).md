**Helpful LXD Reference for getting started:**
- [Linux Containers tutorial by Stéphane Graber](https://stgraber.org/2016/03/15/lxd-2-0-installing-and-configuring-lxd-212/). 

**Setting up LXD:**
- Install thin provisioning tools for LVM 
  - Run 'sudo apt-get update ; sudo apt install thin-provisioning-tools'
- Setup LXD:
  - **Option 1 (recommended):**  LXD 3.0.1 (installed default as deb package on 18.04)
    - Run 'sudo apt install lxd' 
       - Will install/update LXD 
  - **Option 2:** Use LXD > 3.0.x (requires install as snap package).
    - Install LXD as snap package (Note: Snap install may not work well with Terraform LXD plugin)
      - snap info lxd 
      - snap install lxd --channel=stable
    - Migrate existing lxd resources
      - sudo lxd.migrate
        - This step is important and recommended if you have existing resources. 
        - Snap installed lxc and lxd binary will be located under /snap/bin.
    - Validate migration
      - /snap/bin/lxc list          _(must show existing and migrated containers)_
      - /snap/bin/lxc storage list  _(must show existing and migrated storages)_
      - /snap/bin/lxc profile list  _(must show existing and migrated profiles)_
      - /snap/bin/lxc network list  _(must show existing and migrated networks)_
      - /snap/bin/lxc exec < container-name > bash
    - Remove lxd debian package, post migration validation
      - apt remove lxd --purge

- Configure LXD resources (_Optional if using existing resources_):
  - cd ${git-folder}/icp-ce-on-linux-containers
  - Review [lxd-init-preseed-lvm-default.yaml](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/util-scripts/lxd-setup/init-pre-seed/lxd-init-preseed-lvm-default.yaml) and update configuration as needed. 
   - Run 'sudo cat [./util-scripts/lxd-setup/init-pre-seed/lxd-init-preseed-lvm-default.yaml](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/util-scripts/lxd-setup/init-pre-seed/lxd-init-preseed-lvm-default.yaml) | lxd init --preseed' 
  - Verify LXD init: 
    - lxc storage list (shows storage named default) [screenshot](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/3.1.0/console/lxc-commands-example.jpg)
    - lxc network list (shows network name lxdbr0) [screenshot](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/3.1.0/console/lxc-commands-example.jpg)
    - lxc profile list (shows profile name default) [screenshot](https://github.com/HSBawa/icp-ce-on-linux-containers/blob/master/docs/screenshots/3.1.0/console/lxc-commands-example.jpg)

**Create LXD Cluster and Install ICP:**
  - Once LXD is initialized correctly(pre-requisite), follow documentation [Step 1](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/1.0-Create-Base-Linux-Container-Image-For-IBM-Cloud-Private-with-Hashicorp-Packer) and [Step 2](https://github.com/HSBawa/icp-ce-on-linux-containers/wiki/2.0-Create-LXD-Cluster-and-ICP-install-with-Terraform).
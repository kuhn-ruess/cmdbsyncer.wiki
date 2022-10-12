# Ansible Integration
The CMDB Syncer can be used, to deploy Checkmk Agents, register them to Checkmk for TLS and for the Bakery.

## Basics
### Installation
You can either use the Ansible subfolder of this Project directly on the server where the Syncer is installed,
or use it remotely. In this second case, the syncers Rest API is used as Data source.
#### Local Installation
- Change into the CMDB Syncer Directory
- Load his environment (source ENV/bin/activate) (Refer to [[Manual]] if this not is working)
- One Time: Install the additional Requirements: _pip install -r ./ansible/requirements.txt_
- Change to the ansible subdir: cd ./ansible
- You are Ready
#### Remote Installation
- Checkout the Repo like described here: [[Download-Code]]
- Do the steps described here: [[Manual]], but **INSIDE the Ansible Folder** (hint: here you can use an older python3 version)
- Copy the Inventory File: cp cmdbsyncer_inventory_rest local_cmdbsyncer_inventory_rest
- Edit the File and set the URL (beware of Proxy) to the Syncer Installation, and set a Secret:
<img width="442" alt="grafik" src="https://user-images.githubusercontent.com/899110/194554356-07343d56-514b-4ec6-be4a-62c337fe3ee6.png">

- The Secret is set up in the Account:
<img width="555" alt="grafik" src="https://user-images.githubusercontent.com/899110/194554075-b1811176-19e1-4952-b133-f2a3df0950f2.png">
- You are Ready
### Required Information
Ansible needs some Information more, it needs to know on which Checkmk Server the Host is running, or if it is even necessary to do a certain operation like installing an Agent, or do some kind of Registration. For that, the Syncer uses an Inventory Feature. It's basically queries checkmk and asks for all Information the Syncer needs to know. This should run as Cronjob. The Command is:
`./cmdbsyncer checkmk hosts_inventory account`. 
Looks like this:

<img width="406" alt="Bildschirmfoto 2022-10-07 um 14 41 04" src="https://user-images.githubusercontent.com/899110/194555950-94e060db-b17a-4e4a-a126-d27ec1e2225c.png">


After the run, you can verify what the Inventory found, when you check a Host in the Frontend and Scroll to inventory:


<img width="909" alt="Bildschirmfoto 2022-10-07 um 14 47 36" src="https://user-images.githubusercontent.com/899110/194557290-080ef513-e5ce-4809-be00-b5e34ee5e51a.png">

All this Information you can use them to set up the Syncer Rules which controls the Variables for Ansible. Later more on that

### Ansible Variables
The following Variables are used from the Ansible Role. You learn later how to set them:
- cmk_user
- cmk_password
- cmk_server
- cmk_install_agent
- cmk_register_tls
- cmk_register_bakery
- cmk_delete_manual_files
- cmk_linux_tmp
- cmk_agent_receiver_port
- cmk_discovery
- cmk_windows_tmp (Needed for Windows Agent only)
- cmk_main_site (Because of possible distributed Monitoring)
- cmk_main_server

## Using
### Syncer Settings
You can set which Hosts you want to manage via Ansible, or deploy custom Variables to some Hosts with Ansible Host Rules:
<img width="1503" alt="Bildschirmfoto 2022-10-07 um 15 01 58" src="https://user-images.githubusercontent.com/899110/194559994-3a34d7f4-85ff-48e6-baaa-175d5dd40379.png">
But all the Variables you set in the Sub Menu "Rules->Ansible Rules->Custom Variables"
There you can overwrite Rule based the Ansible Variables.
#### Examples
##### Set Checkmk Servername (for Registration based on site name):
<img width="1569" alt="Bildschirmfoto 2022-10-07 um 15 04 22" src="https://user-images.githubusercontent.com/899110/194560456-e2dce60d-ebad-453f-a722-55d461b389c4.png">

#### Set the Credentials Ansible should use contact Checkmk:
<img width="1841" alt="grafik" src="https://user-images.githubusercontent.com/899110/194560796-c53de0c5-ff57-4c06-adfc-4ef5d930fe70.png">

#### Install the Agent when a given Service Output was found:
<img width="1852" alt="Bildschirmfoto 2022-10-07 um 15 07 20" src="https://user-images.githubusercontent.com/899110/194561015-cb1d1237-9991-4a24-9436-d058c279c77c.png">
Likewise, you can configure if to register to bakery or the TLS. Filter for example for the TLS Error message in the Service Output

### Ansible 
Before you run anything in Ansible, use the debug_host feature to check if the Outcome is what you want:
`./cmdbsyncer ansible debug_host HOSTNAME`
The command will tell you all variable outcomes you will have in Ansible.
#### Run Ansible
The only difference between a local CMDB Syncer installation and a remote one is the inventory source.
Change into the ansible dir, make sure you have the environment loaded.
And now you can run Ansible:
`ansible-playbook -i INVENTORY_SOURCE --limit somehost cmdbsyncer_agent_mngmt.yml`
The Inventory source is either the rest plugin you have copied and adapted,
or [cmdbsyncer_inventory](https://github.com/Bastian-Kuhn/cmdb-syncer/blob/main/ansible/cmdbsyncer_inventory)
or [cmdbsyncer_inventory_docker](https://github.com/Bastian-Kuhn/cmdb-syncer/blob/main/ansible/cmdbsyncer_inventory_docker)
All of them just returning the Information from the cmdb syncer formatted as an Ansible compatible inventory




The CMDB Syncer can connect sources like CMDB's and Databases to a Checkmk Installation.
There is a Frontend where rules can be set which effect this process.

To start, refer to the Installation Section. I would recommend using the Docker Compose to get an overview over the system.
Then go to the [[Frontend]]. It's used to set up the [[Configuration]] for the Sources and Targets, the [[Rules]] and you can access the list of Hosts which are fetched from the Source and you see some detail, for example when they are due for the next update check on the Target. Source is referring to the System where you get the Data from, most cases the CMDB, Target is the System where you want to push the data to, mostly Checkmk (But in theory every other API is possible).
To get Data from your Custom Source into the System, you need [[Plugins]]. This is the Tricky part because it requires some Python knowledge, but it's hopefully not that complicated. What can be complicated is the fact that you require some more Modules when for example you directly want to access Databases. Since this is not a good practice anyway, I recommend always use Rest APIs, where no additional Modules are required.
The Final Step then is to set up the needed [[Jobs]] with Cron so that the sync will run. 

## How it works basically
![2022-05-16 Basic Principle](https://user-images.githubusercontent.com/899110/168561296-ee73bd15-9a8a-47aa-bea5-4759309e3849.png)


## And the current full Workflow of the Out of the Box Plugins


![2022-09-15 Systembild](https://user-images.githubusercontent.com/899110/190350123-e8dae735-5130-447a-92c6-fd76557e32d6.png)



## Additional Documentation (extern)
 * https://www.youtube.com/watch?v=UP9P0c0AJMQ&t=8s


## Features
* [[Folder Pools]]
* [[Action Rule Outcomes]]


## Basics
* [[Configuration]]
* [[Frontend]]
* [[Rules]]
* [[Jobs]]

## How Tows
* [[howto_set_attributes]] Set Attributes like IP Address to your Host
* [[howto_ansible]] Use and Setup the Ansible Integration for Windows and Linux

## Advanced
* [[Plugins]] Create an own Plugin
* [[Plugin API]] Functions of the Plugin API

## Installation
* [[Manual]] (For testing and development)
* [[Docker]] (For quick testing and production)
* [[UWSGI]] (For Production without Docker)

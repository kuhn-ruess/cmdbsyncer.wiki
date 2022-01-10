

## Accounts
Accounts Store Credentials for our Sources and Targets.
To add an Account, go to Config->Accounts->Create:

<img width="722" alt="grafik" src="https://user-images.githubusercontent.com/899110/148789449-292fe861-5cb6-42b9-84a7-13915433d965.png">

To add a Checkmk Account, you need to use the Address for the Path to Checkmk, Username, Password for the Automation Secret and you need to enable. 

<img width="675" alt="grafik" src="https://user-images.githubusercontent.com/899110/148793770-25001599-e59a-431a-ad23-20dbaab46b1f.png">


### Source Plugins
For your Source, you likely need to create a plugin. This Plugin can also access the information stored there. (For Safety, make sure you only install Plugins you trust, not that they read steel credentials)
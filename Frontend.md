To access the Frontend, the Application needs to be started either as [[Docker]] Container, [[Manual]] or with [[UWSGI]].
Per default, you will not have any Nginx or Apache as Reverse Proxy. But this is advised for Production. See here how to setup the [[Frontend Login]] (You need a user to login). How to Set up the Reverse Proxy will be described in the [[UWSGI]] link. It's basically the same Mechanism Checkmk also uses.


When you have the Reverse Proxy, just enter https://your-nice-address/path/admin. If there are Problems with links, set the BASE_PREFIX as described in [[UWSGI]] Otherwise, it's http://server-ip:8080/admin. Note that you require the Proxy in any case if you want Encryption. But that is not related to this application, but to the Web server you use. 

As of now, you will see Home, Hosts, Rules and Config.

<img width="428" alt="grafik" src="https://user-images.githubusercontent.com/899110/148797931-35d3c142-8181-49d4-a7fa-23fa25a6b725.png">

In Hosts, you find the List of all objects which are imported. If you run the example plugin, you should see Hosts there. In [[Rules]] you can set the Params used for the export. In case of Checkmk, for example which Hosts you want to import, which of the Labels you want to use as Host Labels, and in which folder you want to place the host.

In Config, you find all [[Configuration]] parts of the System. There you set for example accounts for your plugins. 


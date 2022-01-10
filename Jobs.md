# Jobs
You need at least two Jobs for this system.
One which import the Data (source), one to export it (target).

Both of them will need an Account Configuration. Please refer to [[Configuration]] and the Account Section.

The flask command will list all possible jobs (Plugins automatically register new jobs).
When you use Docker just enter: _docker exec -it cmdbsyncer_api_1 flask_ where cmdbsyncer_api_1 is the container name, when used with compose. 

Without docker, enter the Apps directory, load the Environment with source, and enter flask.
The Output in both cases is the same:

<img width="661" alt="grafik" src="https://user-images.githubusercontent.com/899110/148795701-c8c0bd90-663b-40e5-8efd-961448c84280.png">

A job now, to export to Checkmk would be export_to_cmk-v2. To run it, it would be _flask export_to_cmk-v2 account_name_. Please use in case of Docker the full path from before, account_name needs to refer to the Account Configuration you did, for the plugin to find the Credentials and Address.

As you see on the Screenshot, there are also default Checkmk 1x and 2x import Jobs, which can be used to clone or migrate Checkmk Installations Hosts. 
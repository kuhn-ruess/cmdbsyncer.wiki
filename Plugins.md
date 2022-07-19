# Plugins

In most Cases, I think you want to import Data into Checkmk.
Here I show how to do that. 

I recommend using the file application/plugins/example_source.py as base. Inside this file are comments who describe the functions needed to perform the import. Most Logic will be the part to query the data. The cmdb-syncer part is quite simple. The full documentation can be found here [[Plugin API]]

## Steps in the Plugin
(Refer to the example_source.py to follow that list) 

1. Register a Command Argument, needed to call the Plugin
1. Register needed Parameters, normally just the Account name so that you can fetch e.g. the Credentials from the config.
1. Then actually Fetch the Account config
1. Build the Fetch Logic for your API, so that you have a List of Hosts and their Labels as Dictionary
1. Iterate your Hosts and get the reference based on the hostname
1. Set, if required, the account to it to prevent overwrite from different source
1. Overwrite the Labels
1. Save the object
1. Add some Print Output if needed
1. Done :) 
1. Later: Manage full Host Lifecycle, see [[Plugin API]]




# Set all Kinds of Attributes to Checkmk

If you'd like to, you can use the Label Rules to convert Labels into Checkmk Attributes. Attribute can be everything which is Valid in Checkmk like the IP Address of the host. Let's say you want to set the IP Address. 

First, make sure you have it as a Label inside the CMDB Syncer. That way you are flexible to add as much information as you wan't to the syncer. The only requirement is that you name the label like the Checkmk Attribute. Easy way to find out this Attribute's Name, is to check with the Swagger Documentation provided in Checkmk:

<img width="1469" alt="grafik" src="https://user-images.githubusercontent.com/899110/176394947-bae477a8-de10-445c-91af-e4c6a2ebcff1.png">

In our example, we see the name would be ipaddress

Now set inside the Syncer a Label Rule like that:

<img width="1129" alt="grafik" src="https://user-images.githubusercontent.com/899110/176395457-4e525b9a-6afb-4bb5-9c28-0598f5532cb2.png">

That's it, like this Example you can update every attribute you want inside Checkmk
(And don't forget that the label has to be whitelisted with an Add outcome in order for that to work)
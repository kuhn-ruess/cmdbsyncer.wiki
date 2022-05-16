The Folder Pool is used if you want to import a high number of Hosts into Checkmk, but automatically spread them over your Sites.
This is archived when you define these Folders into the Syncer, and add the Number of total Seats. On Chekmk site you just need to link them then to your remote site. And on the CMDB Syncer Site, you just need to define an Action Rule for the Hosts you want to have in the Pools.

Here is shown how the Folder Pool Config looks like:


<img width="832" alt="grafik" src="https://user-images.githubusercontent.com/899110/168560705-de9fe474-0db2-4df3-b6e0-3e55bd38a0b6.png">


The Action Rule's Outcome must be applied like this:

<img width="889" alt="grafik" src="https://user-images.githubusercontent.com/899110/168561031-30294694-aaaf-451b-9ee9-a688dd10f7c6.png">

If you later decide to move a host out of the pool folder, just create a specific rule which moves the host into a given Folder. The System will then automatic free the seat in the pool after moving the host. 
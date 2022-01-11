## Download Repo
This step is required for any Type of installation. But replace the directory where you download to, matching to the Requirements in your Company or the recommends for your Linux Distribution. Specially if you plan to use Docker, you may not even download the Repo and you deploy it using other Workflows direct from a repository. But if you just want to try out with Docker, ~/git (as Folder in your Homedir) will do (After login, with _mkdir ~/git _you can create such a directory).
If you plan to deploy using UWSGI (which is also fine for Production), you may want to use a Directory like /var/www/cmdb-syncer instead of ~git. 




- Change in a directory where you want to download. In my example, I use ~git, so it's _cd ~git_,
- Clone the Source code: _git clone https://github.com/Bastian-Kuhn/cmdb-syncer.git_
- Change to new directory: _cd cmdb-syncer_
- Now Follow the Description like in [[Docker]], [[UWSGI]] or [[Manual]]
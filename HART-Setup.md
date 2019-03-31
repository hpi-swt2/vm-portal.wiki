This page will try to give you a complete overview on how to setup HART. This setup is written for UNIXoid systems, Windows is currently not supported.  



## Create the first admin
By default, every user that logs in the first time, its role will be `User`. But for changing other users roles, we need to have an admin. Therefore, we need to create the first `Admin`.  
1. Open the rails console in the production environment `RAILS_ENV=production rails c`
2. Get the user you want to appoint as an admin by `user = User.find_by_email("<E-mail address>")`
3. Make him an admin `user.role="admin"
4. And save it (might take some time) `user.save`
5. Now exit the console via `exit` and we have our first admin.

To change a users role to admin, open the rails console by typing `rails console -e production` in your terminal.
An interactive ruby shell will open.
You now have direct access to the HART-backend. To promote a specific user to be an admin, you have to write:
``` ruby
User.find_by_email('my@email.com').update!(role: :admin)
```
Don't forget to replace my@email.com with the email of the user you want to set as admin.


## Setup Git(Hub)
In order to have HART working with Git (let it store its Puppet files in the Git), follow these steps

 1. Create a GitHub user you want to use to perform the pushes. 
 2. For this user create a repository on GitHub you want to use to store your Puppet files in.
 3. Add a SSH-Key following [this](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key) example. The E-Mail has to be the one of the GitHub user, which will perform the pushes to the repository in the end.  
Save the key in `~/.ssh/id_rsa_<GitHub username>` and make sure not to enter a passphrase.
 4. Add the key to the key agent and your GitHub account following [these](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#adding-your-ssh-key-to-the-ssh-agent)  instructions
 5. Edit or create a ssh config file at `~/.ssh/config` containing the following:
 ```
 Host github.com-<GitHub username>
    HostName github.com
    User git
    ServerAliveInterval 30
    ServerAliveCountMax 120
    IdentityFile ~/.ssh/id_rsa_<GitHub username>
 ```
 6. `git clone git@github.com-<GitHub username>:<Repository owner>/<Repository name>.git` once to make sure it works, and to add it to your trusted ssh hosts. You can remove the cloned folder afterwards.
 7. Open up HART and enter the Git settings which can be found here: `/app_settings/1/edit` (Admins only, therefore create the first admin first). They have to look as following:
- Repository URL: `git@github.com-<GitHub username>:<Repository owner>/<Repository name>.git`
- Repository Name: `<Repository name>`
- Git Branch: should be `master`, but you can also define another one
- Github Username: `<GitHub username>`
- Github User E-Mail: `<Github user e-mail>`

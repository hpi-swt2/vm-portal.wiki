This page will try to give you a complete overview on how to setup HART. This setup is written for UNIXoid systems, Windows is currently not supported. 


## Setup Git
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
 6. Go to `/var/www/vm-swt-hrmt-master.eaalab.hpi.uni-potsdam.de/shared/config` and add a `environment_variables.yml` containing the following:
```
development:
    GIT_REPOSITORY_URL: GIT_REPOSITORY_URL
    GIT_REPOSITORY_NAME: GIT_REPOSITORY_NAME
    GITHUB_USER_NAME: GITHUB_USER_NAME
    GITHUB_USER_EMAIL: GITHUB_USER_EMAIL

production:
    GIT_REPOSITORY_URL: git@github.com-hart-bot:hpi-epic/epic-user-config.git
    GIT_REPOSITORY_NAME: epic-user-config
    GITHUB_USER_NAME: hart-bot
    GITHUB_USER_EMAIL: hart@epic-hpi.de

test:
    GIT_REPOSITORY_URL: test_repository_url
    GIT_REPOSITORY_NAME: test_repository_name
    GITHUB_USER_NAME: test_user_name
    GITHUB_USER_EMAIL: test_user_email
```
 7. `git clone git@github.com-hart-bot:hpi-epic/epic-user-config.git` once to make sure it works, and to add it to your trusted ssh hosts. You can remove the cloned folder afterwards.

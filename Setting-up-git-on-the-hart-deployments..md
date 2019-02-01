# Setting up git on the hart deployments.

 0. Ensure git repo has folders Node and Name (place a .keep file in each).
 1. `ssh hrmtadm@vm-swt-hrmt-master.eaalab.hpi.uni-potsdam.de` ask a PO or the teaching staff for the password
 2. Add an [SSH.Key by following these examples](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key) using hart@epic-hpi.de as mail adress and save the key in /home/hrmtadm/.ssh/id_rsa_hart_bot. Make sure not to enter a passphrase.
 3. Add the Key to the key agent [following these instructions](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#adding-your-ssh-key-to-the-ssh-agent) 
 4. [Add the SSH key to your github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
 5. Edit or create a ssh config file at `~/.ssh/config` containing the following:
 ```
 Host github.com-hart-bot
    HostName github.com
    User git
    ServerAliveInterval 30
    ServerAliveCountMax 120
    IdentityFile ~/.ssh/id_rsa_hart_bot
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

 *You should be good to go!*
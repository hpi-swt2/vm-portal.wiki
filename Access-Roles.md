HART is supposed to bring functionality depending on the role a user has    
There will be three types of users:

### user
Everyone who logs in to the tool for the first time with his or her HPI-Account has the role of a "normal" user

### employee
An admin can promote a normal user to an employee

### admin
The admin can see and edit all, and can promote other users to be an admin

The roles have different access as is shown below:

| user | employee| admin |
|---|---|---|
| login, logout  | everything the user does | everything a wimi does  |
| overview of their own vm's  | request vm's  | manage user rights  |
| detailpages of their own vm's  | edit users of his vm's  | see all existing vm's  |
| their profile page  | archive his vm's  | archive vm's  |
| edit ssh-key  |   | manage vm requests  |
|   |   | edit vm-templates  |
|   |   | see hosts  |
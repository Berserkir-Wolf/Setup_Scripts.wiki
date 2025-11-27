## Function

This one is intended to do some of the default settings we use for 365 tenants.
It creates some default exchange rules, and renames the default SharePoint site to make it nicer when synced via OneDrive.

## Status
This is currently in a partially functional state, as it is being modified to be a PowerShell _module_ rather than a script (as it gets used fairly often, and having it be able to be autoloaded in a powershell profile would be _convenient_).

## Todo

- [ ] Exchange
  - [ ]Convert exchange script to function(s), have triggered by parameter
  - [ ] Make AntiSpam a boolean, trigger if true (-spamrules=$true, default $false)
  - [ ] Add extra filters to list
    - [ ] Attachment types etc (-DangerousFiles=$true?, default=$false)
- [ ] Sharepoint
  - [X] Allow setting parameters for tenant name
  - [X] Add function to rename communications folder to work
  - [ ] Add function to create base folder structure from comma separated list via parameter
- [ ] Users
  - [ ] Add ability to pass in csv of users to populate a new tenant as part of the setup process (rather than having to do them through the GUI, because screw clicking through those menus all the time)
- [ ] All
  - [ ] Set up functions to activate if relevant parameter not blank
    - [ ] if tenant specified do rename
    - [ ] if folders specified do create
    - [ ] if ExchangeRules is not false do rules
    - [ ] if CreateUser is not false do UserCreation
      - [ ] Ask for path to user CSV if true
    - [ ] if AddAlias is true add additional mail addresses
      - [ ] If $AddAlias, get all mailboxes and add additional mailalias of "smtp:name@$AdditionalAlias" for each.
## Function
This one is intended to take a specified user profile and copies it into the 'Default' profile folder, to get new user profiles to use it as a template.
It's best run from the SysPrep environment, before running through the OOBE on Windows.

## Status
It is currently in a non/partially functional state, as getting all the relevant permissions etc figured out is a little painful.

## Todo

- [ ] Set Profile
  - [ ] Prompt
- [ ] Test Profile exists
  - [ ] If not, exit/retry?
- [ ] Confirm processing
  - [ ] If yes:
    - [ ] Backup Old Default, confirm success
    - [ ] Create new default
    - [ ] Copy Files
    - [ ] Confirm Success
  - [ ] If no:
    - [ ] exit
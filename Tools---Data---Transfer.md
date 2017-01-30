### Transfer

This tool has been created to help us moving data between production/stating or any other environment or machine you have access.

This tool relies on your public key to get access to the servers. For that reason to make it work you need to stay connected to the vpn.

### Parameters

- **--origin-server**: From which server we want to pull data
- **--origin-path**: Path of the data we want to pull
- **--target-server**: To which server we want to push the data
- **--target-path**: To which path we want to push this data
- **--username**: Useful when your OS username is different than the SSH one

### How it works

1. Check your input and type `yes` to continue
2. Generates a Task Id
3. Connects to the origin server and creates a folder in your user directory in that machine, usually something like `~/.transfer/393109a6-e4a0-11e6-9212-a45e60c4dd97`
4. Copies the data from the path you specified to your user folder we created in step 3
5. Using SCP downloads the data to your machine in a folder called `/transfer_data/393109a6-e4a0-11e6-9212-a45e60c4dd97/`
6. Connects to the target server and creates a folder in your user directory, that is the directory we are going to push the data
7. Via SCP push the data to the folder we created in step 6
8. Moves the content from step 6 to final destination
9. In the previous step we had to do sudo, for that reason you should press enter to finalize the task

### Next steps

- [ ] Given the Task Id do not download the data and just push it to target server
- [ ] Give some help cleaning around some old tasks
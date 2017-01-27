### Transfer

This tool has been created to help us moving data between production/stating or any other environment or machine you have access.

This tool relies on your public key to get access to the servers. For that reason to make it work you need to stay connected to the vpn.

### Parameters

- **--origin-server**: From which server we want to pull data
- **--origin-path**: Path of the data we want to pull
- **--target-server**: To which server we want to push the data
- **--target-path**: To which path we want to push this data

### How it works

1. Generates a Task Id
2. Connects to the origin server and creates a folder in your user directory in that machine, usually something like `~/.transfer/393109a6-e4a0-11e6-9212-a45e60c4dd97`
3. Copies the data from the path you specified to your user folder we created in step 2
4. Using SCP downloads the data to your machine in a folder called `/transfer_data/393109a6-e4a0-11e6-9212-a45e60c4dd97/`
5. Connects to the target server and creates a folder in your user directory, that is the directory we are going to push the data
6. Via SCP push the data to the folder we created in step 5
7. Moves the content from step 6 to final destination
8. In the previous step we had to do sudo, for that reason you should press enter to finalize the task

### Next steps

- [ ] Given the Task Id do not download the data and just push it to target server
- [ ] Give some help cleaning around some old tasks
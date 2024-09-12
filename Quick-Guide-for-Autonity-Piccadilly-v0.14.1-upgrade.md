## Steps to Upgrade AGC client with hotfix v0.14.1 on Piccadilly

Release notes - https://github.com/autonity/autonity/releases/tag/v0.14.1

### Step 1: Pause the validator node
- Please follow the link for the detailed commands - [pause-as-a-validator](https://docs.autonity.org/validators/pause-vali/#pause-as-a-validator)
- Wait till the next epoch so that the validator node is removed from the committee (if present)

### Step 2: Stop the validator node
**_#### NOTE: Please take backup of your node keys if not already_**
- Stop the validator node, if running as a systemd service then just stop the service and wait for few minutes, 
sample command- `systemctl stop autonity.service` or if using docker then stop the docker container and wait for few minutes,
sample command- `docker stop <container_name>`

### Step 3: Upgrade client
- Building from source then follow docs- https://docs.autonity.org/node-operators/install-aut/#install-source
- Using docker - https://docs.autonity.org/node-operators/install-aut/#install-docker
- Please check the installed binary or docker image version before proceeding, it should be v0.14.1

### Step 4: Start the Validator node
- Once the Autonity binary or the docker image is updated as per Step 3, start the validator node
- Make sure it is syncing with the network and there are no errors in the logs, please reach out discord/telegram channels in case any issues

### Step 5: Re-activate validator node
- Once it is confirmed that the node is syncing after the upgrade, reactivate the validator node, [re-activate-a-validator](https://docs.autonity.org/validators/pause-vali/#re-activate-a-validator)
- Wait for the next epoch to confirm.

### Please reach out to discord/telegram channels in case of any issues




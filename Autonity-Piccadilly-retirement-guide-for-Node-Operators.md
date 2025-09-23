## This guide contains steps to retire validator nodes on Piccadilly network.

### Step 1: Pause the Validator if running

Temporarily pause the validator by running below command. Refer to the  [documentation](https://docs.autonity.org/reference/api/aut/#pausevalidator) for more details.

```bash
    aut validator pause --validator 0x49454f01a8F1Fbab21785a57114Ed955212006be | aut tx sign - | aut tx send -
```
### Step 2: Wait for the Current Epoch to End
Ensure the current epoch is completed before proceeding. This avoids any disruption to the consensus protocol.

### Step 3: Cleanup
Do the infrastructure clean-up as per your need.

<END>
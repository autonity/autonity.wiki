## This guide contains steps to test validator metrics push to the centralised metrics infrastructure.

### Step 1: Pause the Validator if running

Temporarily pause the validator by running below command. Refer to the  [documentation](https://docs.autonity.org/reference/api/aut/#pausevalidator) for more details.

```bash
    aut validator pause --validator 0x49454f01a8F1Fbab21785a57114Ed955212006be | aut tx sign - | aut tx send -
```
### Step 2: Wait for the Current Epoch to End
This is a CRITICAL step. Ensure the current epoch is completed before proceeding. This avoids any disruption to the consensus protocol.

### Step 3: Update the Validator Configuration with Metrics Details
Shut down the Validator node to allow safe configuration changes and add following in Validator’s configuration file-

```bash
   --metrics \
   --metrics.influxdb.endpoint https://telemetry.piccadilly.autonity.org  \
   --metrics.influxdb.tags "host=<telegram_username>" \
   --metrics.influxdbv2 \
   --metrics.influxdb.token "token" \
   --metrics.influxdb.bucket "piccadilly_tiber" \
   --metrics.influxdb.organization "autonity" 
```
Replace `host_name` with your `telegram_user_name`, and insert the correct token for authentication (shared separately).

### Step 4: Start and Activate the Validator node
Restart the Validator node. Then `activate` it by using following command. Refer to the [documentation](https://docs.autonity.org/reference/api/aut/#activatevalidator) for further details
```bash
aut validator activate --validator <VALIDATOR_IDENTIFIER_ADDRESS> | aut tx sign - | aut tx send -
```
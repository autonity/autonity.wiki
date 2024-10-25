## This guide contains steps to test validator metrics push to the centralised metrics infrastructure.

### Step 1: Pause the Validator

Temporarily pause the validator by running below command, refer [docs](https://docs.autonity.org/reference/api/aut/#pausevalidator) for details.

```
    aut validator pause --validator 0x49454f01a8F1Fbab21785a57114Ed955212006be | aut tx sign - | aut tx send -
```
### Step 2: Wait for the current Epoch to end
This is a CRITICAL step, please make sure the current epoch is completed before proceeding further. This ensures that pausing doesn’t disrupt the consensus protocol.

### Step 3: Add the metrics details in the Validator Configuration
Shut down the Validator node to allow safe configuration changes and and below in Validator’s configuration file-
```
   --metrics.influxdb.endpoint https://telemetry.bakerloo.autonity.org  \
   --metrics.influxdb.tags "host=host_name" \
   --metrics.influxdbv2 \
   --metrics.influxdb.token "token" \
   --metrics.influxdb.bucket "test_bucket" \

```
Replace `host_name` with your telegram_user_name, and insert the correct token for authentication (shared separately).

### Step 4: Start the Validator node and then `activate` it as below, refer [docs](aut validator activate --validator <VALIDATOR_IDENTIFIER_ADDRESS> | aut tx sign - | aut tx send -)
```
aut validator activate --validator <VALIDATOR_IDENTIFIER_ADDRESS> | aut tx sign - | aut tx send -
```
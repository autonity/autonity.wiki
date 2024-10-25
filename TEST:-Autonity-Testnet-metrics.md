## This guide contains steps to test validator metrics push to the centralised metrics infrastructure.

### Step 1: Pause the Validator

    Temporarily pause the validator by running below command, refer [docs](https://docs.autonity.org/reference/api/aut/#pausevalidator) for 
    details.
    ```
    aut validator pause --validator 0x49454f01a8F1Fbab21785a57114Ed955212006be | aut tx sign - | aut tx send -
    ```
### Step 2: Wait for the Current Epoch to End
This is a critical step, make sure the current epoch is completed before proceeding further. This ensures that pausing doesn’t disrupt the network liveness.

### Step 3: Stop the validator node
Shut down the validator node to allow safe configuration changes.

Step 4: Add the metrics details in the Validator Configuration
Modify the validator’s configuration file by adding the following metrics configuration parameters:
```
   --metrics.influxdb.endpoint https://telemetry.bakerloo.autonity.org  \
   --metrics.influxdb.tags "host=host_name" \
   --metrics.influxdbv2 \
   --metrics.influxdb.token "token" \
   --metrics.influxdb.bucket "test_bucket" \

```

Step 5: Start the Validator node and then `activate` it as below, refer [docs](aut validator activate --validator <VALIDATOR_IDENTIFIER_ADDRESS> | aut tx sign - | aut tx send -)
```
aut validator activate --validator <VALIDATOR_IDENTIFIER_ADDRESS> | aut tx sign - | aut tx send -
```



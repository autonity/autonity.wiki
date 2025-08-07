## Mainnet GV Launch Guide
Hi all, the latest Autonity client [v1.1.2](https://github.com/autonity/autonity/releases/tag/v1.1.2) and Oracle Server [v0.2.5](https://github.com/autonity/autonity-oracle/releases/tag/v0.2.5) have now been released 🚀 These releases will be used for the genesis of Mainnet!

Please follow the guide below to run your nodes and verify that everything works correctly. Please go through the steps at your earliest convenience before our scheduled call on **12th August, Tuesday**, starting at **12:45 UTC** (see file shared on Discord for the calendar invite), with genesis on the same day at 13:00 UTC.

Everyone should come to the call with their nodes and Oracle servers already running, and seeing the logs as per Step 3. below - in which case the launch should go very smoothly as we will just have to wait for the genesis timestamp to pass. If you encounter any issues beforehand please don’t hesitate to reach out.

Before going through the steps below, please see the **Important Notes** below.

### ⚠️  Important Notes
- Ensure you have your `TCP Port 20203` open to allow for consensus gossiping. `TCP Port 20203` is the default port as described [here](https://docs.autonity.org/node-operators/install-aut/#network). If you wish to set a non-default port then you will need to specify this in your enode url which can only be updated post-genesis (as GVs, your enodes are now locked in to the release). For how to specify a non-default consensus port setting in your enode see [here](https://docs.autonity.org/concepts/system-model/#specifying-transaction-and-consensus-ports-in-the-enode-url), and to update your enode see [here](https://docs.autonity.org/validators/migrate-vali/#migrating-validator-node-to-a-new-ipport-address).
- Ensure you include the `--syncmode full` flag when running the Autonity client as a Genesis Validator!
- As this launch is for the genesis of Mainnet there is no need to include a network specific flag. Optionally, if you wish to be explicit you can set `--networkid 65000000`, whilst removing any `--bakerloo` or `--piccadilly` flag.
- A new [configurable parameter](https://github.com/autonity/autonity-oracle/blob/master/config/oracle_config.yml#L7-L10) has been implemented in the Oracle Server `voteBuffer` that prevents the Oracle Server from submitting new oracle values after it has been slashed. This will prevent rapid slashing of stake. By default it is set to 24 hours. 
- If pausing your validator, you should stay online for at least 120 blocks (i.e. ~2 minutes) after the current epoch end. This is so your validator is able to respond to any [AFD](https://docs.autonity.org/concepts/afd/) [accusations](https://docs.autonity.org/concepts/afd/#accusations) against your validator for the latest epoch.
- If building the Oracle Server from source, ensure you use `make autoracle` so that it is built correctly for Mainnet. 
- As a principle, it is best practice to let the oracle server stay shutdown if it encounters a panic condition, and only restart it once the problem has properly been diagnosed - as opposed to enforcing an automatic restart policy. Shutdowns result in missed rewards, but restarts could result in slashing, as there is a [penalty](https://docs.autonity.org/concepts/oafd/#no-reveal-penalties) for submitting but not revealing oracle values.
- Check you have the required ports open for transaction and consensus gossiping, and for oracle to validator node communication (e.g. TCP port `8546`). Please ensure you read through the prerequisites as detailed in the “Register a validator” page under [prerequisites](https://docs.autonity.org/validators/register-vali/#prerequisites).

### Steps
1. Ensure you are using the latest Autonity client release [v1.1.2](https://github.com/autonity/autonity/releases/tag/v1.1.2) and Oracle release [v0.2.5](https://github.com/autonity/autonity-oracle/releases/tag/v0.2.5). The Autonity Client docker image can be found [here](https://github.com/autonity/autonity/pkgs/container/autonity/480778709?tag=v1.1.2), and binary [here](https://github.com/autonity/autonity/releases/download/v1.1.2/autonity-linux-amd64-1.1.2.tar.gz). The Oracle Server docker image can be found [here](https://github.com/orgs/autonity/packages/container/autonity-oracle/480802171?tag=v0.2.5) (use `make autoracle` to build the oracle server from [source](https://github.com/autonity/autonity-oracle/releases/tag/v0.2.5)).

2. Run the Autonity Client and Oracle Server as per your chosen setup, using the keys and information that you have previously supplied to the team [here](https://github.com/autonity/mainnet-gv-data/blob/master/genesis-validator-data/combined.json). Please see the docs for a refresher if you are unsure, or reach out on Discord in the genesis-validators channel.
    - Ensure no `--bakerloo` or `--piccadilly` flag is present in the validator node config.
    - If using docker to run oracle server, then update value of `pluginDir` as mentioned below in `oracle_config.yml` file. (Docs update soon)
       ```
        # FOR DOCKER USERS ONLY
        #Set the directory of the data plugins.
        pluginDir: "/autoracle/plugins"  # Directory for plugins
       ```
    - Please ensure you have carefully read through the "⚠️  **Important Notes**" section above as it contains crucial information on launching your validators!!

3. If your node is successfully running you should see logs similar to the ones below. Specifically, please ensure you see:
        - `Local node is detected MAINNET GENESIS VALIDATOR` indicating your node is indeed a Mainnet GV and you’re ready to launch!
        - The timestamp for genesis is set to `2025-08-12 13:00:00 +0000 UTC`.

    If you do not see the above logs, please reach out before the scheduled call.

    ```
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: INFO [06-05|13:51:56.594] Chain genesis time: 2024-12-11 13:00:00 +0000 UTC
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: WARN [06-05|13:51:56.595] **************************************************************
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: WARN [06-05|13:51:56.595] Local node is detected GENESIS VALIDATOR
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: WARN [06-05|13:51:56.595] Please remain tuned to our Telegram/Discord channel for announcements
    ```

4. Once you can see the above logs, please message @spencercoll1ns on Telegram with your **Mainnet UUID** and confirm that you are ready for Mainnet genesis. This step is crucial, please don't forget to do it!

Thank you again to all of you for participating in the launch of Mainnet! 🔥
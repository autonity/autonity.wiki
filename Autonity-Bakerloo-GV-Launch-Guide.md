## Bakerloo GV Launch Guide
Hi all, the latest Autonity client [v1.1.1](https://github.com/autonity/autonity/releases/tag/v1.1.1) and Oracle Server [v0.2.4](https://github.com/autonity/autonity-oracle/releases/tag/v0.2.4) have now been released 🚀 These releases will be used for the genesis of Bakerloo (a separate Autonity Go Client release will be made for Mainnet, so please don't use this client release for your Mainnet setup!).

Please follow the guide below to run your nodes and verify that everything works correctly. Please go through the steps at your earliest convenience before our scheduled call on **6th August, Wednesday**, starting at **12:45 UTC** (see file below for calendar invite), with genesis at 13:00 UTC.

Everyone should come to the call with their nodes and Oracle servers already running, and seeing the logs as per Step 3. below - in which case the launch should go very smoothly as we will just have to wait for the genesis timestamp to pass. If you encounter any issues beforehand please don’t hesitate to reach out.

Before going through the steps below, please see the **Important Notes** below.

### ⚠️  Important Notes
- Ensure you have your `TCP Port 20203` open to allow for consensus gossiping. `TCP Port 20203` is the default port as described [here](https://docs.autonity.org/node-operators/install-aut/#network). If you choose to set a non-default port then you will need to specify this in your enode url. For how to specify a non-default consensus port setting in your enode see [here](https://docs.autonity.org/concepts/system-model/#separate-channels-for-transaction-and-consensus-gossiping).
- Ensure you include the `--syncmode full` flag when running the Autonity client as a Genesis Validator!
- As this launch is for the genesis of Bakerloo please ensure you include the ` --bakerloo` flag.
- A new [configurable parameter](https://github.com/autonity/autonity-oracle/blob/master/config/oracle_config.yml#L7-L10) has been implemented in the Oracle Server `voteBuffer` that prevents the Oracle Server from submitting new oracle values after it has been slashes. This will prevent rapid slashing of stake. By default it is set to 24 hours. 
- If pausing your validator, you should stay online for at least 120 blocks (i.e. ~2 minutes) after the current epoch end. This is so your validator is able to respond to any [AFD](https://docs.autonity.org/concepts/afd/) [accusations](https://docs.autonity.org/concepts/afd/#accusations) against your validator for the latest epoch.
- If building oracle server from source, ensure using `make autoracle-bakerloo` so that it is build correctly for Bakerloo network. 
- As a principle, it is best practice to let the oracle server stay shutdown if it encounters a panic condition, and only restart it once the problem has properly been diagnosed - as opposed to enforcing an automatic restart policy. Shutdowns result in missed rewards, but restarts could result in slashing, as there is a penalty for submitting but not revealing oracle values.

### Steps
1. Ensure you are using the latest Autonity client release [v1.1.1](https://github.com/autonity/autonity/releases/tag/v1.1.1) and Oracle release [v0.2.4](https://github.com/autonity/autonity-oracle/releases/tag/v0.2.4). The Autonity Client docker image can be found [here](https://github.com/autonity/autonity/pkgs/container/autonity/476121691?tag=v1.1.1), and binary [here](https://github.com/autonity/autonity/releases/download/v1.1.1/autonity-linux-amd64-1.1.1.tar.gz). The Oracle Server docker image can be found [here](https://github.com/orgs/autonity/packages/container/autonity-oracle-bakerloo/476117392?tag=v0.2.4) (use `make autoracle-bakerloo` to build oracle server from source )

2. Run the Autonity Client and Oracle Server as per your chosen setup, using the keys and information that you have previously supplied to the team [here](https://github.com/autonity/bakerloo-gv-data/blob/master/genesis-validator-data/combined.json). Please see the docs for a refresher if you are unsure, or reach out on Discord in the genesis-validators channel.
    - If using docker, then update value of `pluginDir` as mentioned below in `oracle_config.yml` file. (Docs update soon)
       ```
        # FOR DOCKER USERS ONLY
        #Set the directory of the data plugins.
        pluginDir: "/autoracle/plugins"  # Directory for plugins
       ```
    - Please ensure you have carefully read through the "⚠️  **Important Notes**" section above as it contains crucial information on launching your validators!!

3. If your node is successfully running you should see logs similar to the ones below. Specifically, please ensure you see:
        - `Local node is detected GENESIS VALIDATOR` indicating your node is indeed a GV and you’re ready to launch the chain!
        - The timestamp for genesis is set to `2025-08-05 13:00:00 +0000 UTC`.

    If you do not see the above logs, please reach out before the scheduled call.

    ```
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: INFO [06-05|13:51:56.594] Chain genesis time: 2024-12-11 13:00:00 +0000 UTC
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: WARN [06-05|13:51:56.595] **************************************************************
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: WARN [06-05|13:51:56.595] Local node is detected GENESIS VALIDATOR
       Jun 05 13:51:56 autonity-devnet-node-1 autonity[2183]: WARN [06-05|13:51:56.595] Please remain tuned to our Telegram/Discord channel for announcements
    ```

4. Once you can see the above logs, please message @gilfoyle on Discord, or @Yagaraj1 on Telegram with your **Bakerloo UUID** and confirm that you are ready for the Bakerloo genesis. This step is crucial, please don't forget to do it!

### Bakerloo post-genesis Oracle Server plugin update

- Once the Autonity Genesis Foundation creates the AMM marketplace for the ATN-USDC pair on Bakerloo, an announcement will be made to enable the uniswap plugin to source the price of ATN-USDC. 
- Ensure you are already running at least one of the following plugins as a USDC-USD plugin is required: `crypto_coinbase`, `crypto_kraken`, `crypto_coingecko`, or `forex_yahoofinance`.
- Ensure the `oracle_config.yml` is updated with the values below (an example configuration already exists so just uncomment it and update the values accordingly):
```
   - name: crypto_uniswap                          # required, it is the plugin file name in the plugin directory.
     scheme: "ws"                                 # "wss" or "ws" please, default value is "wss" for uniswap plugin.
     endpoint: "replace with your host:port/path"  # Change it with your validator node's web socket RPC endpoint, as the default one isn't for public usage.
     atnTokenAddress:    "0x7152e69E173D631ee7B8df89b98fd25decb7263D" # Wrapped ATN ERC20 contract address on the target blockchain.
     usdcTokenAddress:   "0x90488152F52e1aDc63CaA2CDb6Ad84F3AEC1df3E" # Bridged USDC (Mainnet) / USDCx (Bakerloo) ERC20 contract address on the target blockchain.
     swapAddress:        "0x9709D1709bDE7C59716FE74D3EEad0b1f12D3944" # UniSwap factory contract address on the target blockchain.
```
- You don’t need to restart your oracle server to load the `crypto_uniswap` plugin with the new configuration. Simply follow these steps:  
  1. Move the `crypto_uniswap` plugin out from your plugin directory, which will immediately stop it on the oracle server.  
  2. Then place the `crypto_uniswap` plugin back into your plugin directory, which will automatically start it with new configs on the oracle server.  
```Shell
Stopping the plugin, example logs:
2025-08-19T17:07:15.872+0100 [INFO]  *oracleserver.OracleServer0x09428E8674496e2D1E965402F33A9520c5fCBbE2: removing plugin: name=crypto_uniswap
2025-08-19T17:07:15.873+0100 [DEBUG] crypto_uniswap.crypto_uniswap: 2025/08/19 17:07:15 [DEBUG] plugin: plugin server: accept unix /tmp/plugin1864795179: use of closed network connection
2025-08-19T17:07:15.876+0100 [INFO]  crypto_uniswap: plugin process exited: path=./plugins/crypto_plugins/crypto_uniswap pid=111615
2025-08-19T17:07:15.876+0100 [DEBUG] crypto_uniswap: plugin exited
2025-08-19T17:07:15.876+0100 [INFO]  crypto_uniswap: plugin exist: name=crypto_uniswap
Starting the plugin, example logs:
2025-08-19T17:08:08.067+0100 [INFO]  *oracleserver.OracleServer0x4B07239Bd581d21AEfcdEe0c6dB38070F9A5FD2D: watched plugins fs event: file=plugins/crypto_plugins/crypto_uniswap event=CREATE
2025-08-19T17:08:08.068+0100 [INFO]  *oracleserver.OracleServer0x4B07239Bd581d21AEfcdEe0c6dB38070F9A5FD2D: new plugin discovered, going to setup it: : crypto_uniswap=-rwxrwxr-x
2025-08-19T17:08:08.068+0100 [DEBUG] crypto_uniswap: starting plugin: path=./plugins/crypto_plugins/crypto_uniswap args=[./plugins/crypto_plugins/crypto_uniswap]
2025-08-19T17:08:08.084+0100 [DEBUG] crypto_uniswap.crypto_uniswap: plugin address: address=/tmp/plugin4049782839 network=unix timestamp=2025-08-19T17:08:08.084+0100
2025-08-19T17:08:08.085+0100 [INFO]  crypto_uniswap: plugin is up and running: name=crypto_uniswap state="{false v0.2.6 wss://127.0.0.1:9966/ [ATN-USDC NTN-USDC NTN-ATN] 0}"
```

Thank you again to all of you for participating in the launch of Bakerloo! 🔥
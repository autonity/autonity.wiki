# Steps for next block leader [0xd3D7f504ECa96b8FB7AE6f288D9FCCC5470f12D0](https://piccadilly.autonity.org/address/0xd3D7f504ECa96b8FB7AE6f288D9FCCC5470f12D0) (running as systemd service)
### Step 1: Block incoming and outgoing traffic for all IPs (For iptables legacy version below commands will work, please reach out on Telegram with your iptable version in case any issues)
- Block all outgoing traffic on consensus(20203) and execution channels(30303)
```
# Block all outgoing traffic on port 20203, 30303
sudo iptables -I ufw-user-output 1 -p tcp --dport 20203 -j DROP && sudo iptables -I ufw-user-output 1 -p udp --dport 20203 -j DROP && sudo iptables -I ufw-user-output 1 -p tcp --dport 30303 -j DROP && sudo iptables -I ufw-user-output 1 -p udp --dport 30303 -j DROP

# Block all incoming traffic for TCP and UDP protocol on port 20203,30303
sudo iptables -I ufw-user-input 1 -p tcp --dport 20203 -j DROP && sudo iptables -I ufw-user-input 1 -p udp --dport 20203 -j DROP && sudo iptables -I ufw-user-input 1 -p tcp --dport 30303 -j DROP && sudo iptables -I ufw-user-input 1 -p udp --dport 30303 -j DROP

# Block the traffic from one p2p client also, currently online and using other than default port for execution channel
sudo iptables -I ufw-user-input 4 -p tcp --dport 12303 -j DROP && sudo iptables -I ufw-user-input 5 -p udp --dport 12303 -j DROP
sudo iptables -I ufw-user-output 4 -p tcp --dport 12303 -j DROP && sudo iptables -I ufw-user-output 5 -p udp --dport 12303 -j DROP

# Save the firewall rules
sudo netfilter-persistent save
```
### Step 2: Clear txpool and start the Autonity client and provide a RPC connection with `eth,txpool,web3` api enabled.
```
Node89 RPC endpoint: http://37.27.36.131:8545
```

### Step 3: Clearmatics Node Ops team will send a tx to the node89, and confirm that tx is added in the txpool.

### Step 4: Clearmatics Node OPs team will confirm that the above tx is added to the CTL validator nodes' txpool.

### Step 5: Node89 need to shutdown Autonity client gracefully.

### Step 6: Remove the firewall rules blocking traffic on consensus and execution channels
```
sudo iptables -D ufw-user-input 4 && sudo iptables -D ufw-user-input 3 && sudo iptables -D ufw-user-input 2 && sudo iptables -D ufw-user-input 1
sudo iptables -D ufw-user-output 4 && sudo iptables -D ufw-user-output 3 && sudo iptables -D ufw-user-output 2 && sudo iptables -D ufw-user-output 1

# Confirm that all above rules are deleted successfully
sudo iptables -L -n
```

### Step 7: Add firewall by using below commands to block incoming traffic from the validators not responded to comms.
```
# This command adds a firewall rule to block the incoming traffic from the IPs in the list.
export IPs="51.79.77.103,109.123.248.143,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I ufw-user-input 3 -s $ip -j DROP; done && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

# To confirm that IP tables are updated correctly, run below
sudo iptables -L ufw-user-input -n  -v 
```
- Add firewall by using below commands to block incoming traffic from the validators not responded to comms.
```
# This command adds a firewall rule to block the outgoing traffic to the IPs in the list and saves the rules
export IPs="51.79.77.103,109.123.248.143,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I ufw-user-output 3 -s $ip -j DROP; done && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

# To confirm that IP tables are updated correctly, run below
sudo iptables -L ufw-user-output -n  -v 
```
### Step 8: Run the below `ping-test.sh` script to test incoming rules are correctly applied, it should return `not reachable` for all the IPs if the iptable rules are correctly applied
```
#!/bin/bash

# List of IP addresses to ping
IP_LIST=(
    "51.79.77.103"
    "94.130.143.122"
    "188.241.240.197"
    "213.199.58.9"
    "88.99.94.149"
    "34.89.21.71"
)

# Ping each IP address
for IP in "${IP_LIST[@]}"; do
    echo "Pinging IP: $IP"
    if ping -c 4 "$IP" &> /dev/null; then
        echo "Success: $IP is reachable."
    else
        echo "Failure: $IP is not reachable."
    fi
    echo
done
```

### Step 9: - Define a [Systemd Timer Unit](https://man7.org/linux/man-pages/man5/systemd.timer.5.html) (`systemd` equivalent of `cron` jobs), to start the Autonity service, at a fixed (`UTC`) point in the future, and ensuring NTP has synchronised with [time-sync.target](https://man7.org/linux/man-pages/man8/systemd-time-wait-sync.service.8.html),  (Note: time given as an example, exact time to be defined):

For an existing Systemd service (`/etc/systemd/system/autonity.service`):
```
[Unit]
Description=Autonity (Piccadilly)
Requires=time-sync.target
After=time-sync.target

[Service]
Restart=always
# Include all additional flags specific for your setup
ExecStart=/absolute/path/to/autonity --piccadilly

[Install]
WantedBy=default.target
```

Perform a quick test on the systemd `autonity.service`:
```
sudo systemctl daemon-reload
sudo systemctl enable autonity.service
sudo systemctl start autonity.service
sudo systemctl status autonity.service
```

Autonity should start successfully, if it does not, investigate the errors. If logs look healthy, then disable the service:
```
sudo systemctl stop autonity.service
sudo systemctl disable autonity.service
```

Define a Systemd Timer Unit, to start at a future point (`/etc/systemd/system/autonity.timer`):
```
[Unit]
Description=Run Autonity (Piccadilly) at 12:30 UTC on Wednesday, 14 August 2024
Requires=time-sync.target
After=time-sync.target

[Timer]
OnCalendar=2024-08-14 12:30:00 UTC
Persistent=true

[Install]
WantedBy=timers.target
```

After creating the `autonity.service` and `autonity.timer` files, reload systemd and start the timer:
```
sudo systemctl daemon-reload
sudo systemctl enable autonity.timer
sudo systemctl start autonity.timer
```

Check that the `autonity.timer` is connected to the `autonity.service` and it is set to start at the predefined time:
```
sudo systemctl status autonity.timer
```

The systemd status, should return something similar to:
```
● autonity.timer - Run Autonity (Piccadilly) at 12:30 UTC on Wednesday, 14 August 2024
     Loaded: loaded (/etc/systemd/system/autonity.timer; enabled; vendor preset: enabled)
     Active: active (waiting) since Tue 2024-08-13 14:48:20 UTC; 50min ago
    Trigger: Wed 2024-08-14 12:30:00 UTC; 20h left
   Triggers: ● autonity.service

Aug 13 14:48:20 ubuntu-16gb-hel1-1 systemd[1]: Started Run Autonity (Piccadilly) at 12:30 UTC on Wednesday, 14 August 2024.
```
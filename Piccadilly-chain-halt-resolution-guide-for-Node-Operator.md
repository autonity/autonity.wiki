# Steps for Autonity client running as systemd service (Debian, Ubuntu)
- Add firewall by using below commands to block incoming traffic from the validators not responded to comms.
```
# This command adds a firewall rule to block the incoming traffic from the IPs in the list and save it
export IPs="51.79.77.103,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I INPUT 1 -s $ip -j DROP; done && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

# To confirm that IP tables are updated correctly, run below
sudo iptables -L INPUT -n  -v 
```
- Add firewall by using below commands to block outgoing traffic to the validators not responded to comms.
```
# This command adds a firewall rule to block the outgoing traffic to the IPs in the list and save it
export IPs="51.79.77.103,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I OUTPUT 1 -s $ip -j DROP; done && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

# To confirm that IP tables are updated correctly, run below
sudo iptables -L OUTPUT -n  -v 
```
- Run the below `ping-test.sh` script to test incoming rules are correctly applied, it should return `not reachable` for all the IPs if the iptable rules are correctly applied
```
#!/bin/bash

# List of IP addresses to ping
IP_LIST=(
    "51.79.77.103"
    "213.199.58.9"
    "88.99.94.149"
    "34.89.21.71"
)

# Ping each IP address
for IP in "${IP_LIST[@]}"; do
    echo "Pinging IP: $IP"
    if ping -c 4 "$IP" &> /dev/null; then
        echo "Please check your firewall rules: $IP is still reachable."
    else
        echo "Firewall rules are added: $IP is not reachable."
    fi
    echo
done
```
- Delete the `transactions.rlp` file after taking back-up
```
rm -rf <path_of_autonity_chaindata_directory>/autonity/transactions.rlp
```
- Define a [Systemd Timer Unit](https://man7.org/linux/man-pages/man5/systemd.timer.5.html) (`systemd` equivalent of `cron` jobs), to start the Autonity service, at a fixed (`UTC`) point in the future, and ensuring NTP has synchronised with [time-sync.target](https://man7.org/linux/man-pages/man8/systemd-time-wait-sync.service.8.html),  (Note: time given as an example, exact time to be defined):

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

After creating the service and timer files, reload systemd and start the timer:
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

# Steps for Autonity client running using docker

- Add firewall in DOCKER-USER chain to block incoming/outgoing traffic from/to the list of IPs and savieEnsure that `DOCKER-USER` chain exists, and run below command to create it. 
```
sudo iptables -N DOCKER-USER 2>/dev/null || true && sudo iptables -I INPUT -j DOCKER-USER && sudo iptables -I OUTPUT -j DOCKER-USER && export IPs="51.79.77.103,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I DOCKER-USER 1 -s $ip -j DROP; done; sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

```
- Confirm the rules are added properly in the `DOCKER-USER` chain, also do the test by running the above  `ping-test.sh` script from inside 
the docker container

```
sudo iptables -L  DOCKER-USER -n  -v
```

- Use the host system's `cron` service to start the Docker container at the specified time (it is crucial to ensure that the system clock has synchronised with NTP, and that it is in the UTC timezone):
```
# Corresponds to 12:30 UTC on Wednesday, 14 August
30 12 14 8 3 docker start autonity_container
```
# To remove the firewall rules post resolution of chain halt (for systemd users)
- Please run below commands to remove the firewall rules from OUTPUT and INPUT chains (update the chain names as per your local iptables) 
```
# Sample rule list to remove from the INPUT and OUTPUT chains of iptables
DROP       all  --  34.89.21.71          0.0.0.0/0           
DROP       all  --  88.99.94.149         0.0.0.0/0           
DROP       all  --  213.199.58.9         0.0.0.0/0           
DROP       all  --  51.79.77.103         0.0.0.0/0

# To remove the incoming firewall rules run below, if using custom chains then please update the command accordingly
sudo iptables -D INPUT -s 34.89.21.71 -j DROP && sudo iptables -D INPUT -s 88.99.94.149 -j DROP && sudo iptables -D INPUT -s 213.199.58.9  -j DROP && sudo iptables -D INPUT -s 51.79.77.103 -j DROP 

# To remove the outgoing firewall rules run below, if you using custom chains then please update the command accordingly
sudo iptables -D OUTPUT -s 34.89.21.71 -j DROP && sudo iptables -D OUTPUT -s 88.99.94.149 -j DROP && sudo iptables -D OUTPUT -s 213.199.58.9  -j DROP && sudo iptables -D OUTPUT -s 51.79.77.103 -j DROP 

# Save the iptables
sudo netfilter-persistent save

# command to check the firewall rules list
sudo iptables -L -n 

```
# To remove the firewall rules post resolution of chain halt (for docker users)
- Please run below commands to remove the firewall rules from OUTPUT, INPUT and DOCKER-USER chains if using docker (update the chain names as per your local iptables) 
```
# Run below command 
sudo iptables -D INPUT -j DOCKER-USER && sudo iptables -D OUTPUT -j DOCKER-USER && export IPs="51.79.77.103,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -D DOCKER-USER -s $ip -j DROP; done; sudo iptables -F DOCKER-USER && sudo iptables -X DOCKER-USER && sudo netfilter-persistent save

# command to check the firewall rules list
sudo iptables -L -n 
```
# Steps for Autonity client running as systemd service (Debian, Ubuntu)
- Add firewall by using below commands to block incoming traffic from the validators not responded to comms.
```
# This command adds a firewall rule to block the incoming traffic from the IPs in the list and save it
export IPs="51.79.77.103,109.123.248.143,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I INPUT 1 -s $ip -j DROP; done && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

# To confirm that IP tables are updated correctly, run below
sudo iptables -L INPUT -n  -v 
```
- Add firewall by using below commands to block incoming traffic from the validators not responded to comms.
```
# This command adds a firewall rule to block the outgoing traffic to the IPs in the list and save it
export IPs="51.79.77.103,109.123.248.143,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I OUTPUT 1 -s $ip -j DROP; done && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

# To confirm that IP tables are updated correctly, run below
sudo iptables -L OUTPUT -n  -v 
```
- Run the below `ping-test.sh` script to test incoming rules are correctly applied, it should return `not reachable` for all the IPs if the iptable rules are correctly applied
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
# Steps for Autonity client running using docker

- Add firewall in DOCKER_USER chain to block incoming traffic from the list of IPs and savieEnsure that `DOCKER-USER` chain exists, and run below command to create it. 
```
sudo iptables -N DOCKER-USER 2>/dev/null || true && sudo iptables -I INPUT -j DOCKER-USER && export IPs="51.79.77.103,109.123.248.143,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I DOCKER-USER 1 -s $ip -j DROP; done; && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

```
- Add firewall in DOCKER_USER chain to block outgoing traffic to the list of IPs and savieEnsure that `DOCKER-USER` chain exists, and run below command to create it.
```
sudo iptables -N DOCKER-USER 2>/dev/null || true && sudo iptables -I OUTPUT -j DOCKER-USER && export IPs="51.79.77.103,109.123.248.143,213.199.58.9,88.99.94.149,34.89.21.71" && for ip in ${IPs//,/ }; do sudo iptables -I DOCKER-USER 1 -s $ip -j DROP; done && sudo apt-get install -y netfilter-persistent && sudo netfilter-persistent save

```
- Confirm the rules are added properly in the `DOCKER-USER` chain, also do the test by running the above  `ping-test.sh` script from inside 
the docker container

```
sudo iptables -L  DOCKER_USER -n  -v
```

# Real DevOps / Kubernetes-level networking

## In this lab, you’ll build something very close to how Docker actually works internally.

## What You’ll Build
Namespaces talk to each other, and Namespaces get internet access.
```
 (EC2 Host Network)
                 |
             eth0 (internet)
                 |
              [ NAT ]
                 |
             bridge br0
            /           \
        veth1         veth2
        /               \
     ns1               ns2
   10.0.0.2         10.0.0.3
```

Step 1 — Create Namespaces
```
sudo ip netns add ns1
sudo ip netns add ns2
```

Step 2 — Create veth Pairs (2 pairs now)
```
sudo ip link add veth1 type veth peer name veth1-br
sudo ip link add veth2 type veth peer name veth2-br
```

Step 3 — Move One End into Namespaces
```
sudo ip link set veth1 netns ns1
sudo ip link set veth2 netns ns2
```

Step 4 — Create Bridge (like docker0)
```
sudo ip link add name br0 type bridge
sudo ip addr add 10.0.0.1/24 dev br0
sudo ip link set br0 up
```

Step 5 — Attach veth to Bridge
```
sudo ip link set veth1-br master br0
sudo ip link set veth2-br master br0

sudo ip link set veth1-br up
sudo ip link set veth2-br up
```

Step 6 — Configure Namespaces
ns1:
```
sudo ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth1
sudo ip netns exec ns1 ip link set veth1 up
sudo ip netns exec ns1 ip link set lo up
sudo ip netns exec ns1 ip route add default via 10.0.0.1
```

ns2:
```
sudo ip netns exec ns2 ip addr add 10.0.0.3/24 dev veth2
sudo ip netns exec ns2 ip link set veth2 up
sudo ip netns exec ns2 ip link set lo up
sudo ip netns exec ns2 ip route add default via 10.0.0.1
```

Step 7 — Test Internal Connectivity
`sudo ip netns exec ns1 ping 10.0.0.3`

Step 8 — Enable Internet Access (NAT 🔥)
Enable IP forwarding
`sudo sysctl -w net.ipv4.ip_forward=1`

Add NAT rule (VERY IMPORTANT)
Replace eth0 if different:
`sudo iptables -t nat -A POSTROUTING -o ens5 -j MASQUERADE`

Step 9 — Test Internet
```
sudo ip netns exec ns1 ping 8.8.8.8
64 bytes from 8.8.8.8: icmp_seq=1 ttl=...
```

## What you just built: You literally created
```
Component	      Real System
br0	         -   docker0 bridge
veth pairs	 -  container interfaces
namespaces	 -   containers
NAT	         -   Docker outbound internet
```

What docker does under the hood:
`container → veth → docker0 → iptables NAT → internet`
How does Docker container access internet? -> veth connects container to bridge, bridge routes traffic, iptables NAT masquerade traffic via HOST interface.














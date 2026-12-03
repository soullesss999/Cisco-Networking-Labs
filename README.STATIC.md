Static Routing and Floating Static Routes

## Objective

The objective of this lab was to configure static routes between two routers and implement floating static routes to provide a backup path when the primary WAN connection fails.

## Network Topology

The topology consists of:
- Two routers (Router0 and Router1)
- Two switches
- Two end devices (PC0 and PC2)
- A primary serial connection
- A secondary serial connection for redundancy
<img width="825" height="567" alt="image" src="https://github.com/user-attachments/assets/b5643982-8f6c-44ad-ae7b-9db192b9374b" />


### IP Addressing

| Device | Interface / Network | IP Address |
|---|---|---|
| PC0 | LAN | 192.168.1.2/24 |
| Router0 | LAN gateway | 192.168.1.1/24 |
| Router0 | Primary serial | 103.140.79.1 |
| Router1 | Primary serial | 103.140.79.2 |
| Router0 | Backup serial | 10.0.0.1/30 |
| Router1 | Backup serial | 10.0.0.2/30 |
| Router1 | LAN gateway | 192.168.5.1/24 |
| PC2 | LAN | 192.168.5.3/24 |

## Part 1 – Static Routing

Configured static routes to allow communication between the two remote LAN networks.

**Router0:**
```cisco
ip route 192.168.5.0 255.255.255.0 103.140.79.2
```

**Router1:**
```cisco
ip route 192.168.1.0 255.255.255.0 103.140.79.1
```

### Verification

Used the following commands:

```cisco
show ip route
show running-config
ping 192.168.5.3
```

Successfully verified communication between PC0 and PC2.

## Part 2 – Floating Static Routes

Configured a secondary serial connection between the routers using the `10.0.0.0/30` network.

Floating static routes were configured with an administrative distance of 10.

**Router0:**
```cisco
ip route 192.168.5.0 255.255.255.0 10.0.0.2 10
```
<img width="700" height="708" alt="image" src="https://github.com/user-attachments/assets/b176d50e-de93-48c9-846c-7b2ee36ee1ca" />

**Router1:**
```cisco
ip route 192.168.1.0 255.255.255.0 10.0.0.1 10
```
<img width="678" height="677" alt="image" src="https://github.com/user-attachments/assets/19ee7ced-06fc-4e03-82b1-5b4379024bad" />

The primary static routes have an administrative distance of 1, while the backup routes have an administrative distance of 10.

Therefore, the primary routes are preferred under normal operating conditions.

## Part 3 – Failover Testing

To simulate a primary link failure, the primary serial interface was administratively shut down.

```cisco
interface serial [primary-interface]
shutdown
```

### Expected behaviour

1. The primary connection becomes unavailable.
2. The primary static route is removed from the routing table.
3. The floating static route becomes the preferred route.
4. Traffic is forwarded through the secondary serial connection.
5. When the primary connection is restored, the route with the lower administrative distance becomes preferred again.

Restored the interface:

```cisco
interface serial [primary-interface]
no shutdown
```

## Verification Commands

| Command | Purpose |
|---|---|
| `show ip route` | Inspect routing table and route selection |
| `show ip interface brief` | Check interface status and IP addresses |
| `show interfaces serial 2/1` | Inspect serial interface status |
| `show running-config` | Verify configured static routes |
| `ping` | Test end-to-end connectivity |
<img width="700" height="708" alt="image" src="https://github.com/user-attachments/assets/b176d50e-de93-48c9-846c-7b2ee36ee1ca" />
<img width="678" height="677" alt="image" src="https://github.com/user-attachments/assets/19ee7ced-06fc-4e03-82b1-5b4379024bad" />
## Key Concepts Learned

- Static routing and next-hop configuration.
- Understanding directly connected, local and static routes.
- Administrative Distance (AD) and route preference.
- Floating static routes for network redundancy.
- Automatic failover and failback.
- Troubleshooting serial connectivity and routing issues.

## Conclusion

Successfully configured static routing and floating static routes between two routers. Tested the backup connection by simulating a primary link failure and verified that the router could use the alternative path.

This lab demonstrated how administrative distance can be used to implement a simple but effective network redundancy mechanism.

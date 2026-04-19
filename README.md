# SDN Path Tracing with Mininet and Ryu

This project shows how packet paths can be observed in a small SDN setup using a Ryu controller and a Mininet topology. The controller learns hosts, installs forwarding rules, and prints the forwarding path while traffic is running.

## Project Summary

The idea is to capture the route taken by packets across the network and verify both successful forwarding and failure behavior. When a host sends traffic, the controller reacts to `packet_in` events, learns MAC addresses, decides the output port, and records the switch that handled the packet.

## What This Demo Shows

- MAC learning on each switch
- Flow installation with OpenFlow 1.3
- Packet path logging in the controller console
- Normal connectivity testing with ICMP
- Failure behavior when a link is taken down

## Environment

- Mininet
- Ryu Controller
- OpenFlow
- Ubuntu VM

## Source File

- [path_tracer.py](path_tracer.py)

## How It Works

The controller starts by sending packets to the controller port for unknown destinations. After the first packets are observed, it learns source MAC addresses and creates flow rules for later packets. During execution, the console prints the switch ID and the source and destination MAC addresses so the packet route can be traced.

## Commands Used

1. Start the Ryu controller

```bash
ryu-manager path_tracer.py
```

2. Launch Mininet with a remote controller

```bash
sudo mn --topo linear,3 --controller remote
```

3. Test connectivity between hosts

```bash
h1 ping -c 5 h3
```

4. Check the installed flow entries

```bash
sh ovs-ofctl dump-flows s1
```

5. Simulate a failure

```bash
link s1 h3 down
h1 ping -c 5 h3
```

## Observed Results

- Normal traffic reaches the destination with replies from `h3`
- The controller logs packets as they pass through the switches
- Flow entries appear after traffic starts
- When the link is disconnected, the ping fails as expected

## Test Notes

- Success case: `h1` can ping `h3` and the packet route is shown in the controller log
- Failure case: disconnecting the link prevents delivery and the ping does not succeed

## Screenshots

- Network topology: [screenshots/topology.png](screenshots/topology.png)
- Controller and topology startup: [screenshots/topology.png](screenshots/topology.png)
- Flow table output: [screenshots/flow table.png](screenshots/flow%20table.png)
- Successful ping and path output: [screenshots/ping normal and path.png](screenshots/ping%20normal%20and%20path.png)
- Failed ping output: [screenshots/error message.png](screenshots/error%20message.png)

## Conclusion

The controller demonstrates practical SDN path tracing by combining MAC learning, OpenFlow flow installation, and live packet logging in Mininet.

## References

- Mininet documentation
- Ryu documentation

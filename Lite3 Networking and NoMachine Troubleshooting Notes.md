# Lite3 Networking / NoMachine Troubleshooting Notes

## Initial Problem

NoMachine stopped working after introducing a secondary WiFi adapter
(Alfa USB adapter) for robot connectivity while remaining connected to
eduroam on the internal laptop WiFi.

Symptoms:
- NoMachine timed out initially
- SSH eventually worked
- NoMachine produced:
  "Session negotiation failed"
  "Cannot create a new display"

This initially appeared to be an X11 / NoMachine issue.

---

## Root Cause

The problem turned out to be a routing/network topology issue.

The Lite3 exposes multiple internal hosts:

| Host | Purpose | IP |
|------|------|------|
| Motion host | AP/router/controller | 192.168.2.1 / internal 192.168.1.120 |
| Perception host (Jetson) | GUI / ROS / NoMachine | 192.168.1.103 |

The laptop connected to the robot AP on the `192.168.2.x` subnet.

The perception host remained on the internal `192.168.1.x` subnet.

Previously, routing/NAT apparently allowed direct access to
`192.168.1.103`, but this was no longer functioning automatically.

As a result:
- SSH connected to the motion host instead of the perception host
- NoMachine failed because the motion host has NX installed but no GUI/Xorg

---

## Diagnostic Clues

Key discoveries:

### Motion host indicators

```bash
ip addr
```
showed:

```bash
eth1 192.168.1.120/24
```

and /home/ysc contained:

```bash
Lite3_MotionSDK
No X server present
startx not found.
```

```bash
which Xorg
```

returned nothing.

This indicated the wrong host had been reached.

## Fix

Add an explicit route on the laptop:

```sudo ip route add 192.168.1.0/24 via 192.168.2.1```

Verify:

```ip route get 192.168.1.103```

Expected result:

```192.168.1.103 via 192.168.2.1 dev wlp0s20f0u4i3``` (or respective interface)

After this:

SSH to 192.168.1.103 worked

NoMachine connected correctly again

### Notes

The Alfa adapter was NOT the root problem.

The actual issue was discovering/changing to the AP-facing motion host subnet, combined with missing routing between the external AP subnet
and the internal perception subnet.

The motion host already had:

IP forwarding enabled
permissive iptables forwarding rules

The missing piece was the client-side route.
# NAT vs Internet Gateway (AWS)

## Building blocks

| Term | Meaning | Analogy |
|---|---|---|
| IP address | A number that identifies a machine on a network, e.g. `10.0.1.5` | A postal address |
| Public IP | Reachable from anywhere on the internet | A street address |
| Private IP | Only works inside one network (`10.x`, `172.16–31.x`, `192.168.x`) | "Room 12" inside an office building |
| VPC | My own isolated network inside AWS | A rented office building |
| Subnet | A section of a VPC | A floor of the building |
| Route table | Rules for which "door" traffic leaves through | Signs in a corridor |

## The problem

- A website must be reachable **by** the public.
- A database must **never** be reachable by the public, but still needs to reach **out**, for example to download security updates.

One kind of door can't do both safely, so AWS has two.

## The two doors

**Internet Gateway (IGW):** the VPC's two-way front door to the internet. It only works for resources that have a public IP. It maps that public IP to the server's private IP, one to one.

**NAT Gateway:** lets servers in a **private** subnet start connections **out** to the internet, but blocks anyone on the internet from starting a connection **in**. It sits in a **public** subnet and sends its traffic **through** the IGW. It's an addition to the IGW, not a replacement.

Analogy: the IGW is the building's front door. The NAT Gateway is a receptionist who posts letters for staff in the back offices using the building's return address. She hands the replies back to whoever asked, and bins anything a stranger sends to "Room 12".

## What happens when a private server runs `apt update`

1. Its route table says "internet traffic → NAT Gateway".
2. The NAT Gateway swaps the sender address (private IP → its own public IP) and remembers the conversation.
3. The traffic leaves through the IGW to the update server.
4. The reply comes back to the NAT Gateway, which looks up who asked and passes it back.

A connection that nobody inside started has no entry in the NAT Gateway's memory, so it's dropped.

## Public vs private is decided by the route table

**Public subnet:**

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |
| `0.0.0.0/0` | `igw-...` |

**Private subnet:**

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |
| `0.0.0.0/0` | `nat-...` |

- `10.0.0.0/16` covers every address inside the VPC. `local` means delivered inside the VPC.
- `0.0.0.0/0` means "everywhere else", the internet.

There is no "public" switch on a subnet. A subnet is public because its route table points to the IGW.

## What breaks

| Symptom | Likely cause |
|---|---|
| A private server's `apt update` times out | No `0.0.0.0/0 → nat-...` route |
| NAT Gateway exists, but it still times out | The NAT Gateway was placed in a private subnet |
| A public server can't be reached | No public IP, or a security group blocks the port |
| A surprisingly big bill | NAT Gateways are charged per hour and per GB. Delete them after practice sessions |

## I've already used NAT

- **My home router:** all my devices share one public IP.
- **My VirtualBox VM:** the network adapter is set to "NAT". The VM can reach the internet, but I'd need a **port forwarding** rule to SSH *into* it from Windows.

Check it on the VM:

```bash
ip a              # the VM's private address, e.g. 10.0.2.15
curl ifconfig.me  # the public address the internet sees
```

The two are different, because the sender address was rewritten on the way out.

## Beyond the basics

- A NAT Gateway lives in one Availability Zone, so production setups use one per zone.
- VPC endpoints let private servers reach AWS services like S3 without going through NAT, which costs less.
- IPv6 uses an egress-only internet gateway instead of NAT.

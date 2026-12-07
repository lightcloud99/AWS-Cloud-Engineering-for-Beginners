# Amazon EFS Shared File System Lab

Create one file system, mount it on two instances in **two different Availability Zones**,
and write to it from both at the same time.

> **The one thing this lab proves:** an EBS volume is one disk for one instance in one
> zone. An EFS file system is one set of files, shared by many instances, across every
> zone in the region — live, with no snapshot and no copying.

**Region used throughout:** `us-east-1`
**AMI:** Amazon Linux 2023
**Instance type:** `t3.micro`

📺 **Watch the walkthrough:** https://youtu.be/-mYBkZFP-Ec
📚 **Full free course:** https://www.youtube.com/playlist?list=PLV6bFfc-yYjE
📲 **WhatsApp channel:** https://whatsapp.com/channel/0029Vb5shmgHAdNSCeIrXC0i

---

## 1. Launch two instances in two AZs

| | Instance A | Instance B |
|---|---|---|
| Name tag | `efs-a` | `efs-b` |
| AMI | Amazon Linux 2023 | Amazon Linux 2023 |
| Type | `t3.micro` | `t3.micro` |
| Subnet | public subnet in **us-east-1a** | public subnet in **us-east-1b** |
| Auto-assign public IP | Enable | Enable |
| Security group | SSH (22) from **My IP** | the same one |
| Key pair | your existing key pair | the same one |

**Write down the name of the security group.** Step 3 depends on it.

---

## 2. Create the file system

EFS console → **Create file system**

| Setting | Value |
|---|---|
| Name | `efs-demo` |
| VPC | ⚠️ the **same VPC** as your instances |
| File system type | **Regional** |

> **Regional, not One Zone.** One Zone is cheaper but lives in a single Availability
> Zone, which defeats the point of this lab. Regional is also the type the free tier
> covers.

Wait for the state to reach **Available**.

### Look at the mount targets

Click into `efs-demo` → the **Network** tab.

```
Availability zone   Subnet ID        IP address    Security groups     State
us-east-1a          subnet-0a1b…     172.31.12.40  sg-default          Available
us-east-1b          subnet-0c2d…     172.31.28.17  sg-default          Available
```

> Your IP addresses will differ — they come from your VPC's CIDR range. The default
> VPC uses `172.31.0.0/16`; a VPC you built yourself will show something else.

A **mount target** is a network interface with a private IP, in a subnet, in one
Availability Zone. It's the doorway your instance connects to.

Two things to take from this screen:

1. **One per zone.** No mount target in an instance's AZ means that instance cannot
   mount the file system at all.
2. **Each has its own security group**, and right now it's the VPC default — which does
   not know your instances. That's what we fix in step 3.

---

## 3. Open port 2049

This is the step people skip, and it is the number one reason an EFS mount fails.

**Create the security group** — VPC console → **Security groups** → **Create security group**

| Setting | Value |
|---|---|
| Name | `efs-sg` |
| Description | `NFS from the app instances` |
| VPC | ⚠️ your VPC |
| Inbound rule | Type **NFS** (port 2049 fills in), Source = **your instances' security group** |

> Use the **security group** as the source, not a CIDR block. Any instance carrying that
> group can then reach the file system, and the rule never needs updating as instances
> come and go.

**Attach it to the mount targets** — EFS → `efs-demo` → **Network** → **Manage**

For **every** mount target: remove the default security group, add `efs-sg`, **Save**.

> Fix every zone. Fixing only one leaves the instance in the other zone hanging, and
> the symptom looks identical to the problem you just solved.

Wait for the mount targets to return to **Available**.

---

## 4. Mount it — on both instances

Run all of this on **instance A**, then again on **instance B**.

```bash
# 1 — the EFS client (in the AL2023 repositories)
sudo dnf install -y amazon-efs-utils

# 2 — a mount point
sudo mkdir /mnt/efs

# 3 — mount it (substitute your own file system ID)
sudo mount -t efs -o tls fs-0a1b2c3d /mnt/efs

# confirm
df -hT /mnt/efs
```

```
Filesystem     Type  Size  Used Avail Use% Mounted on
127.0.0.1:/    nfs4  8.0E     0  8.0E   0% /mnt/efs
```

> ### ⚠️ Notice what is NOT here: `mkfs`
> There is no disk to format. AWS runs the file system; your instance is a client
> connecting to it. If you find yourself looking in `/dev` for something to format,
> you have the wrong mental model — EFS is not a block device.

> The size reads as effectively unlimited. You are billed for what you actually store,
> not for that number.

> **Why does it say `127.0.0.1`?** Because of the `-o tls` flag. The EFS client runs a
> local proxy that encrypts your traffic before it leaves the instance, so the mount
> points at localhost. That is correct and expected. Mount without `-o tls` and you'll
> see `fs-0a1b2c3d.efs.us-east-1.amazonaws.com:/` instead.

---

## 5. Write from A, read on B

**On instance A:**

```bash
echo "Written on instance A, in us-east-1a." | sudo tee /mnt/efs/proof.txt
sudo mkdir /mnt/efs/efs-lab
ls -R /mnt/efs
```

**On instance B:**

```bash
ls -R /mnt/efs
cat /mnt/efs/proof.txt
```

```
Written on instance A, in us-east-1a.
```

Different instance, different Availability Zone — and the file is simply there. No
snapshot, no new volume, no waiting.

---

## 6. Prove it's shared, not copied

This is the part an EBS volume cannot do.

**On instance A**, leave this running:

```bash
watch -n 1 ls -l /mnt/efs
```

**On instance B**, write a file:

```bash
echo "And this one came from instance B, in us-east-1b." | sudo tee /mnt/efs/from-b.txt
```

`from-b.txt` appears in instance A's window within a second or two, without touching
instance A at all.

**On instance A** (`Ctrl+C` out of `watch` first):

```bash
cat /mnt/efs/from-b.txt
```

Two instances. Two Availability Zones. One set of files. Both reading, both writing.

---

## 7. Make the mount survive a reboot

Do this on **instance A** (the same applies to B — the entry is identical on both).

```bash
sudo nano /etc/fstab
```

Add this at the **bottom**, on its own line:

```
fs-0a1b2c3d:/ /mnt/efs efs _netdev,tls,noresvport 0 0
```

Note the `:/` after the file system ID.

> **`_netdev` is not optional.** It tells the system to wait for networking before
> attempting the mount. Without it the machine tries to reach a network file system
> before it has a network, and boot can stall.

**Test it before you ever reboot:**

```bash
sudo umount /mnt/efs
sudo mount -a
df -hT /mnt/efs
```

`sudo mount -a` must print **nothing at all**. Silence means every line parsed and
mounted. Any output means it's still wrong — fix it before rebooting.

> **Parse error?** You have a missing or extra field, or your line merged with the one
> above it. Run `cat -n /etc/fstab` and check line by line.

---

## 8. Clean up

EFS is billed per GB-month, and it is more expensive per GB than EBS.

**On both instances:**

```bash
sudo umount /mnt/efs
```

**On instance A**, remove the `/etc/fstab` line you added — otherwise the next reboot
hangs looking for a file system that no longer exists.

```bash
sudo nano /etc/fstab
```

**In the console:**

1. **EFS** → `efs-demo` → **Delete** → type the file system ID to confirm
2. **VPC** → **Security groups** → delete `efs-sg`
3. **EC2** → terminate `efs-a` and `efs-b`

> Deleting the file system deletes its mount targets with it. That's simpler than EBS,
> where volumes and snapshots live on separate pages and both have to be cleaned up
> by hand.

**Free tier:** 5 GB/month of EFS Standard on a Regional file system, free for the first
12 months. One Zone file systems are not included.

---

## Appendix — the one-click way (EFS Quick Create)

The EC2 **Launch instance** wizard can do all of the above for you. Under
**Configure storage → File systems**, choose **EFS**, and you get two checkboxes:

| Checkbox | What it does |
|---|---|
| Automatically create and attach the required security groups | Creates an **instance** SG allowing NFS 2049 outbound, and a **mount target** SG allowing 2049 inbound from that instance SG |
| Automatically mount shared file system by attaching required user data script | Generates user data that installs `amazon-efs-utils`, creates the mount point and writes the `/etc/fstab` entry |

**Prerequisites and catches:**

- You must select a **subnet** under Network settings first, or the EFS option stays greyed out
- Ticking the user data box **overwrites any user data you already entered**
- Not available for Windows instances
- A file system made by **Quick Create** gets these defaults, which differ from the EFS
  console's own defaults: automatic backups **on**, General Purpose performance mode,
  **Bursting** throughput mode (the EFS console defaults to Elastic), encryption at rest
  with the `aws/elasticfilesystem` key, and a 30-day lifecycle policy
- Those automatic backups create recovery points in **AWS Backup**, on a separate page,
  which persist and bill after the file system is deleted

Verify a Quick Create mount the same way:

```bash
df -T
```

The type shows as `nfs4` and the source as `fs-0a1b2c3d.efs.us-east-1.amazonaws.com:/`.

**Use the checkbox in real work. Do the lab by hand first** — when a mount hangs, the
checkbox can't tell you that port 2049 is closed, and you will need to know.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `mount` hangs with no output | Port 2049 not open to your instance | Add an NFS rule on the mount target's security group, source = the instance's SG |
| `unknown filesystem type 'efs'` | `amazon-efs-utils` not installed | `sudo dnf install -y amazon-efs-utils` |
| Works in one AZ, hangs in the other | Only one mount target got the new SG | Apply `efs-sg` to **every** mount target |
| `mount: ... failed to resolve` | No mount target in that instance's AZ | Add one on the Network tab |
| Boot stalls after editing fstab | `_netdev` missing | Add it, and test with `sudo mount -a` before rebooting |

**Debug in this order when a mount hangs:** security group on the mount target →
mount target exists in this AZ → `amazon-efs-utils` installed → file system ID correct.
It's almost always the first one.

---

## Command reference

```bash
# both instances
sudo dnf install -y amazon-efs-utils
sudo mkdir /mnt/efs
sudo mount -t efs -o tls fs-0a1b2c3d /mnt/efs
df -hT /mnt/efs

# instance A
echo "Written on instance A, in us-east-1a." | sudo tee /mnt/efs/proof.txt
sudo mkdir /mnt/efs/efs-lab
watch -n 1 ls -l /mnt/efs

# instance B
cat /mnt/efs/proof.txt
echo "And this one came from instance B, in us-east-1b." | sudo tee /mnt/efs/from-b.txt

# persistent mount
# fs-0a1b2c3d:/ /mnt/efs efs _netdev,tls,noresvport 0 0
sudo umount /mnt/efs && sudo mount -a && df -hT /mnt/efs
```

---

## EBS vs EFS

| | EBS | EFS |
|---|---|---|
| Lives in | one Availability Zone | the whole Region |
| Attaches to | one instance at a time | thousands, simultaneously |
| You see | a raw block device | a folder, over the network |
| You format it | yes — `mkfs`, once | never |
| Capacity | fixed, you pick the size | elastic, grows as you write |
| Operating system | Linux and Windows | Linux only |
| Cost per GB | cheaper | you pay for the sharing |
| What bites you | wrong device name wipes a disk | port 2049 blocked — mount hangs |

**Reach for EBS** when one server needs a disk.
**Reach for EFS** when many servers need the same files.

---

## Resources created

| Resource | Name | Scope |
|---|---|---|
| EC2 instance | `efs-a` | us-east-1a |
| EC2 instance | `efs-b` | us-east-1b |
| EFS file system (Regional) | `efs-demo` | us-east-1 — regional |
| Mount targets | *(created automatically)* | one per AZ |
| Security group | `efs-sg` | NFS 2049 from the instance SG |

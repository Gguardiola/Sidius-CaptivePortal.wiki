## Two network interfaces

You need one network interface for internet access (external) and the interface that its going to listen to the Access point (internal). The users will auth through the Access point and forwaded to the external interface handled by the firewall rules.

**Example:**

<img src="https://i.imgur.com/LHL7BYm.png" alt="example1" width="900px">

**SAFETY TIP:**
With a proper router you can make VLANs to increase your network security. With VLANs it is possible to deny access to internet from other devices connected to the main switch or router.

<img src="https://i.imgur.com/VyIEpPK.png" alt="example2" width="600px">

## Linux Machine

SIDIUS PROJECT is made to run on any Linux distribution but some of them may require some software that is not pre-installed.

 Has been tested on:
 - <strong>Ubuntu Server 18.04</strong>
 -  <strong>Ubuntu Desktop 18.04</strong>

Make sure that the system is updated and upgraded:

```
apt-get update
```

```
apt-get upgrade
```

## SSL Certificate
To prevent users browsers from blocking internet access because it detects an MITM, we will going to need an official certificate (no, a self-signed one does not work)

WIP
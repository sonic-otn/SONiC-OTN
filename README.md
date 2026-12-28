# SONiC-OTN Project Overview/Working in Progress

## Charter
sonic-otn-wg will focus on enabling SONiC to support optical transport equipment, including
* Optical transponders/muxponders.
* Optical line equipment such as optical amplifiers, wavelength selective switches.  
* Optical DWDM/Grey pluggable modules on switching/routing equipment.
* Packet-optical device (ex. [Cassini](https://telecominfraproject.com/oopt/)) with both packet and optical functionality (Stretched goal).

The following diagrams illustrate end to end network deployment with SONiC as open source NOS for both packet and optical network.

<img src="assets/sonic-otn-transponder-open-line-system.png" alt="transponder and open line system with sonic-otn" style="zoom: 50%;" />

<img src="assets/sonic-otn-packet-optical-system.png" alt="packet optical and open line system with sonic-otn" style="zoom: 40%;" />

## Contribution Artifacts to SONiC Community
* Expand SAI with Optical Transport objects and APIs. 
* Contribution to SONiC code base for support optical transport devices:
  - sonic-ot-vendorA.bin, for all devices of vendorA.
  - sonic-ot-vendorB.bin, for all devices of vendorB.
  - sonic-ot-vs.img.gz, Virtual optical device. 
  - ONIE images for optical device families.

With above deliverables, SONiC effectively becomes a network operating system (NOS) supporting both packet switch and optical transport white box. Work-in-progress source code repository in [Github](https://github.com/sonic-otn/sonic-buildimage).

### Project management
You can join the sonic-otn community from [here](https://lists.sonicfoundation.dev/g/sonic-wg-otn), and biweekly meeting from [LFX](https://app.lfx.dev/meetings/96333742157?password=0a05d426-b42f-46ba-a21c-4261a4cb8b7f)

### High Level Design
Please find sonic-otn high level design [here](https://github.com/sonic-otn/SONiC/tree/otn-hld/doc/otn) which defines the design objectives and approaches of this project.

## SONiC Upstream PRs

| Repository | Summary | Status | Contributors | Reviewers | PR Link |
| --- | --- | --- | --- | --- | --- |
| opencomputeproject/SAI | Support OTN OA and VOA | Merged | Molex | Alibaba | [#2217](https://github.com/opencomputeproject/SAI/pull/2217) |
| sonic-net/sonic-sairedis | Support OTN OA and VOA | Merged | Molex | Alibaba, Accelink | [#2077](https://github.com/sonic-net/sonic-sairedis/pull/2077) |
| sonic-net/sonic-swss-common | Add OTN attenuator and amplifier Redis DB tables | Merged | Molex | Microsoft, Cisco, Accelink | [#1223](https://github.com/sonic-net/sonic-swss-common/pull/1223) |
| sonic-net/sonic-buildimage | Add SONiC YANG models for OTN attenuators and amplifiers | Open | Molex | Alibaba, Nokia | [#28707](https://github.com/sonic-net/sonic-buildimage/pull/28707) |
| sonic-net/SONiC | Sonic-MGMT MDB extensions: OTN | Open | Nokia | Not recorded | [#1701](https://github.com/sonic-net/SONiC/pull/1701) |

## sonic-otn Internal PRs and Design Documents

| Repository | Summary | Status | Contributors | Reviewers | PR / Document Link |
| --- | --- | --- | --- | --- | --- |
| sonic-otn/sonic-swss | Support OTN attenuator and amplifier | Merged | Molex | Accelink | [#3](https://github.com/sonic-otn/sonic-swss/pull/3) |
| sonic-otn/sonic-buildimage | Add OTN virtual platform, extensions, and CLI filter | Open | Molex | Not recorded | [#31](https://github.com/sonic-otn/sonic-buildimage/pull/31) |
| sonic-otn/sonic-mgmt-common | Support multiple databases | Open | Nokia | Alibaba, Accelink | [#14](https://github.com/sonic-otn/sonic-mgmt-common/pull/14) |
| sonic-otn/SONiC | SONiC-OTN High-Level Design (HLD) | In progress | Alibaba, Microsoft, Molex, Nokia, Cisco, Accelink | Not recorded | [HLD Document](https://github.com/sonic-otn/SONiC/blob/otn-hld/doc/otn/sonic-otn-developer-guide.md) |



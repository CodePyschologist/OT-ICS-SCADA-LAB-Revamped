# Water Treatment SCADA Lab

**OT / ICS Security Home Lab**

A small industrial control system that monitors a simulated water tank, built to learn how SCADA works and how attacks against it are detected.

`OpenPLC v3` · `Ignition` · `Modbus TCP` · `Perspective HMI` · `Splunk` (detection phase)

- [Diagrams](DIAGRAMS.md) — Purdue model, network, and the two data links
- [Build walkthrough](BUILD.md) — step by step, with the failures and their causes

---

## 01 · The project

A real water treatment plant does not run on spreadsheets and someone turning valves by hand. It runs on a layered stack of industrial computers. Sensors in the field report water levels, a controller decides when to run a pump, an operator watches it all on a screen, and a database records the history so engineers can look back. That whole stack is SCADA, short for Supervisory Control and Data Acquisition.

This lab rebuilds that stack with free and open tools, on virtual machines, on a single laptop. The plant is a simulated water tank that fills and drains. Everything above it, the controller, the operator screen, the historian, is real software talking over a real industrial protocol. The protocol it uses, Modbus TCP, runs in actual plants today. Nothing here is a mock-up of SCADA. It is SCADA, scaled down.

## 02 · The goal

The point is to understand OT security from the inside, because the moving parts of a control system make a lot more sense once you have wired them together yourself. A PLC, a Modbus link, an HMI, a historian: easy to read about, much clearer once they are running in front of you and breaking.

The second goal is to have a target. Once the plant works, a friend attacks it and tries to tamper with the process while I work to detect the intrusion. Red versus blue on the same system. The detection side is the part this lab is really building toward.

> In 2021 an attacker remotely accessed the operator screen at a water treatment plant in Oldsmar, Florida, and raised the level of sodium hydroxide in the drinking water by a factor of one hundred. An operator caught it on screen and reverted it. That incident is the model for the attack phase here, and this lab is a safe replica of what was targeted.

## 03 · The machines

Everything runs in VMware on an isolated Host-Only network, so the lab cannot reach the internet and the internet cannot reach it. The subnet is `192.168.10.0/24`.

| Machine | IP | Role |
|---|---|---|
| Ubuntu Server 24.04 | `192.168.10.30` | The PLC. Runs OpenPLC v3, and Splunk for the detection phase. |
| Windows 11 | `192.168.10.20` | The SCADA side. Runs Ignition (gateway, HMI, historian) and the OpenPLC Editor. |
| Kali Linux | `192.168.10.40` | The attacker machine for the next phase. |

Host-Only keeps the lab sealed off, which is correct for security work, but it also means the VMs have no internet. Installing software on Ubuntu means switching the adapter to NAT, installing, then switching back to Host-Only with the static `192.168.10.30`. Skipping that switch back is a common reason the VMs appear to stop talking to each other.

---

*Tools: VMware Workstation, OpenPLC v3, Ignition by Inductive Automation, Modbus TCP, Sysmon, Splunk, Kali Linux. The process is simulated. The protocols and the architecture are real.*

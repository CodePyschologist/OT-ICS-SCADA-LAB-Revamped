# Diagrams

[← back to overview](README.md)

Where each part sits, how the machines connect, and the detail about the data flow that causes the most confusion.

## 01 · The Purdue model

OT networks are not flat. They are organized into levels, and that layout has a name: the Purdue model. The most safety-critical machines sit at the bottom, ordinary office IT sits at the top, and traffic is meant to move only between neighbouring levels. It is the most useful map in OT security, because almost every attack is a story about something reaching a level it should not have. Here is the model with the lab mapped onto it.

```
┌───────────┬──────────────────────────────────────────────────────────┐
│ LEVEL 4/5 │ Enterprise IT                                            │
│           │ Email, ERP, corporate network. Not built here, but where │
│           │ an attacker usually lands first before working downward. │
├───────────┼──────────────────────────────────────────────────────────┤
│ LEVEL 3.5 │ IT/OT DMZ                                                 │
│           │ Firewall boundary between office and plant floor. The    │
│           │ wall Oldsmar got past. Here: isolation between VMs.      │
├───────────┼──────────────────────────────────────────────────────────┤
│ LEVEL 3   │ Site operations                                          │
│           │ Historian and security monitoring. Real plants: OSIsoft  │
│           │ PI, a SOC on Splunk. Here: Ignition historian + Splunk.  │
├───────────┼──────────────────────────────────────────────────────────┤
│ LEVEL 2   │ Area supervisory control                                 │
│           │ HMI and engineering workstation. The control room.       │
│           │ Here: Ignition Perspective HMI + OpenPLC Editor.         │
├───────────┼──────────────────────────────────────────────────────────┤
│ LEVEL 1   │ Basic control                                            │
│           │ The PLC running the logic. Real: Allen-Bradley/Siemens.  │
│           │ Here: OpenPLC v3 running a tank fill and drain program.   │
├───────────┼──────────────────────────────────────────────────────────┤
│ LEVEL 0   │ Physical process                                         │
│           │ Sensors and actuators: level transmitter, pump motor.    │
│           │ Here: simulated inside the PLC program.                  │
└───────────┴──────────────────────────────────────────────────────────┘
```

Read from the bottom, the lab is one sentence. The process is controlled by the PLC, supervised by the operator on the HMI, and archived by the historian. The attack phase is an intruder reaching down from a higher level to write a bad value into the PLC, which is the exact move the levels exist to prevent.

## 02 · The network

Three VMs on one isolated subnet, `192.168.10.0/24`, Host-Only so nothing leaks in or out.

```
        192.168.10.0/24  (Host-Only, isolated)

  ┌────────────────────────┐     ┌────────────────────────┐
  │ Ubuntu Server 24.04    │     │ Windows 11             │
  │ 192.168.10.30          │     │ 192.168.10.20          │
  │ OpenPLC v3 + Splunk    │     │ Ignition + OpenPLC Ed. │
  │ Level 1                │     │ Levels 2 and 3         │
  └────────────────────────┘     └────────────────────────┘

  ┌────────────────────────┐
  │ Kali Linux             │
  │ 192.168.10.40          │
  │ Attacker box           │
  └────────────────────────┘
```

## 03 · The two data links

There are two separate connections in this system, and they are easy to confuse. Keeping them straight is the difference between a working build and hours lost to a connection that looks fine but moves no data.

```
  LINK 1 — program upload
  ┌─────────────────┐   upload program file   ┌─────────────────┐
  │ OpenPLC Editor  │ ──────────────────────► │ OpenPLC Runtime │
  │ writes program  │                         │ runs program    │
  └─────────────────┘                         └─────────────────┘

  LINK 2 — live data
  ┌─────────────────┐   Modbus TCP : 502      ┌─────────────────┐
  │ Ignition (HMI)  │ ◄─────────────────────► │ OpenPLC Runtime │
  │ reads + displays│   live process data     │ serves registers│
  └─────────────────┘                         └─────────────────┘
```

The top link is how the program reaches the PLC. Logic written in the Editor is uploaded to the runtime. In v3 that upload goes through the runtime's own web page, which is the main reason v3 is easier to run than v4. Once the program is loaded and running, the Editor is no longer involved.

The bottom link is how the operator screen gets live data. Ignition is the Modbus master. It connects to the PLC on port `502` and repeatedly requests the current values. The PLC is the Modbus slave that answers. The HMI tank and the historian both feed off this link, not the Editor.

> The screen shows data coming over Modbus on port 502. The program arrives by a completely different path. Pointing Ignition at an HTTPS port instead of 502 produces a connection that looks alive while no real data decodes. An open port is not the same as the right protocol being on it.

One more detail. Inside the program an output word is `%QW0`, but over Modbus that same value lands at holding register **HR1**, not HR0, because Modbus counts from one. A tag showing "Bad" quality usually clears once the register is shifted by one.

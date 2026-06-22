# Build walkthrough

[← back to overview](README.md)

The steps to get the working system up, and the failures that came with each. The [diagrams](DIAGRAMS.md) cover the layout if you want that first.

## 01 · Install the PLC

OpenPLC v3 builds from source and installs itself as a service with a built-in web interface, which is the reason to pick it over v4. On the Ubuntu machine:

```bash
# git is usually already present
sudo apt-get update
sudo apt-get install -y git
cd ~
git clone https://github.com/thiagoralves/OpenPLC_v3.git
cd OpenPLC_v3
./install.sh linux
```

The build compiles everything and can take close to an hour on a VM. It should run uninterrupted. When it finishes, the runtime starts on its own and serves a web page on port `8080`.

> The v3 repo is marked End of Life and points to v4. For a lab that is fine, and v3 is the better choice here. Its web interface lets you see and run the controller directly. v4 is headless, configured through files and an API, and fails in ways that are hard to observe. For a first build, being able to watch the controller's state is worth more than the newer architecture.

## 02 · Open the web interface

From the Windows machine's browser, go to `http://192.168.10.30:8080` and log in with `openplc` / `openplc`. That password would be changed in any real setting. In a sealed lab it stays, and the fact that ICS gear ships with weak defaults is itself part of the subject.

## 03 · Write and upload the program

In the OpenPLC Editor, the tank is a short Structured Text program: a level value that rises while the pump is off and falls while it runs, oscillating between roughly twenty and ninety percent. The Editor's "Generate program for OpenPLC Runtime" option produces a `.st` file. Under **Programs** in the web interface, that file uploads and the runtime compiles it. This upload through the web page is the step v4 made difficult, where the program would compile but never actually transfer to the runtime.

## 04 · Turn on Modbus and run

Under **Settings**, enable the Modbus server. This is the switch that makes the PLC listen on port `502` for Ignition. Then press **Start PLC**. Confirm it from the Ubuntu terminal:

```bash
sudo ss -tlnp | grep -E ':(502|8080)'
```

The result should show `LISTEN` on both `0.0.0.0:8080` and `0.0.0.0:502`. A missing 502 means the Modbus server is off or the program is not running. Checking the socket at the OS level is more reliable than the UI, which can report success while nothing is actually listening.

## 05 · Connect Ignition to the PLC

In the Ignition Gateway, add a device under **Config, Device Connections**: Modbus TCP, hostname `192.168.10.30`, port `502`, Unit/Slave ID `1`. Once it shows Connected, create OPC tags mapped to the PLC's registers. The offset matters: the program's `%QW0` appears at holding register HR1, not HR0, because Modbus counts from one. One tag for the tank level is enough to start.

## 06 · Build the screen

In the Ignition Designer, open the Perspective project, create a View, drop a Cylindrical Tank on it, and bind its `value` property to the tank-level tag. Then create a Page and set that View as its Primary View, or the browser has nothing to draw. The page loads at `localhost:8088/data/perspective/client/WaterTreatment` and the tank tracks the live value.

> "View Not Found" in the browser means the Page exists but no View is bound to it, or the View is empty. Bind a View as the Page's Primary View, put at least one component on it, and hard refresh. This is a configuration issue, not a network one.

## 07 · Add the historian

History requires a real tag, not just a screen expression. On the tank-level tag, enable History and choose a storage provider; Ignition's built-in historian works for a lab. Then drop a Time Series Chart on the HMI and point it at that tag's history. The live tank and the recorded trend together are what a plant operator actually relies on.

## 08 · What broke, and why

The steps above are clean. Getting through them was not. The failures are worth keeping, because understanding why a control system fails quietly is most of the work in OT security.

| Symptom | Cause |
|---|---|
| "Connected" on port 8443 or 8543, but the HMI was blank | Those are HTTPS ports, not Modbus. Ignition's Modbus driver was aimed at a web port, so the connection looked alive but no register data could decode. Open port, wrong protocol. |
| PLC stuck in ERROR with a watchdog warning | The program had crashed, and on v4 it was never actually uploaded to the runtime, only compiled. A controller with no running program serves nothing. |
| Port 502 refused to listen even after being enabled | Ports below 1024 are privileged on Linux. A non-root process cannot bind them, so the Modbus server failed silently. v3's service runs with enough privilege to bind 502. A non-privileged port like 1502 is the fallback if it ever resists. |
| Nothing between the VMs worked after a reboot | One machine was left on NAT, so the two VMs sat on different subnets and could not see each other. `ip a` is the first thing to check before anything else. |
| Editing a config file changed nothing | A mistyped path opened an empty file and saved the change into a file that did not exist. An editor that opens blank or reports a missing directory has the wrong path. Tab completion and `find` avoid it. |

The common thread is the v4 versus v3 decision. v4 hides its state behind files and an API, so a failure leaves nothing to look at. v3 puts the controller on a web page with the program, the run state, and the Modbus toggle all visible. The switch turned an all-night problem into a short sequence of clicks. For learning, an observable system beats a newer one that cannot be watched.

## 09 · Next phase

With the plant working, the lab becomes a range. From the Kali box, the attacker sends unauthorized Modbus writes to the PLC on port 502, forcing the tank level or pump to a value the operator never set. Modbus has no authentication, so the protocol accepts the malicious write without complaint, which is the point of the exercise. Defense is detection: Sysmon and Splunk on the Ubuntu host, with an alert that fires on a Modbus connection from `192.168.10.40` or on register writes that did not originate from Ignition. Catching that write, and documenting the investigation, is the next deliverable.

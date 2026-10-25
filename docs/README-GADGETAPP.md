# gadgetapp: Desktop USB Gadget Control

`gadgetapp` provides a local desktop interface to the same Linux USB gadget
configuration managed by `gadgetconfig`. Load a definition, enable it, watch
the USB state, and simulate unplug/replug without moving the cable.

![gadgetapp showing an EEM gadget](../images/gadgetapp_eem.png)

## Before You Start

Use a Linux system with a gadget-capable USB controller and connect its
device/OTG port to the host using a data-capable cable. On a Raspberry Pi,
enable the appropriate controller overlay and `libcomposite` as described in
the [main README](../README.md#enable-gadget). A normal USB host-only port
cannot present a gadget.

Install `gadgetconfig` using the main README's instructions. The package does
not automatically install its optional Python helpers. On Raspberry Pi OS,
the GUI and its status views need:

```bash
sudo apt install python3-tk python3-inotify python3-commentjson \
  python3-magic python3-termcolor net-tools
```

Launch from a terminal in the Pi's graphical session:

```bash
gadgetapp
```

The app relaunches itself through `sudo`, preserving display authorization,
then detaches from the terminal. You may be prompted for your password before
the window appears. A working graphical display is required; use the CLI or
MCP service for headless access.

## Load and Enable a Gadget

1. Click **Add definition** and choose a JSON definition. The initial location
   is `/etc/gadgetservice`; examples also live in the checkout's `definitions/`.
2. The **ECM**, **EEM**, **ETH**, **MDLM**, **NCM**, and **RNDIS** buttons open
   the same chooser with filename filters. They do not generate configurations;
   choose **all files** if the required definition is hidden.
3. Select the gadget name in the drop-down. Names come from the JSON's top-level
   keys, not the filename. A name-conflict dialog lets you load a renamed copy.
4. Click **Enable "name"**. This binds the gadget to the USB device controller
   (UDC), allowing the connected USB host to enumerate it.
5. Select the enabled gadget and click **Disable "name"** before switching to
   another. **Remove "name"** deletes a disabled definition from ConfigFS,
   not the original JSON file.

Only one gadget can be enabled through this interface at a time. Closing the
window does not disable or remove it. Definitions created in ConfigFS are
runtime state; loading a file does not make it a persistent boot configuration.
The separate `gadget` systemd service uses `/etc/gadgetservice/default.json`.

## USB Connection and Identity

The large UDC button shows the active gadget and controller state. Green
`configured` means the host completed USB configuration. Clicking it in that
state soft-disconnects; clicking it in another active-gadget state requests
connection. This does not delete the definition or change its descriptors.
It is a USB connection control, not the same operation as disabling a gadget.

**auto serialnumber** is on by default when loading definitions. It substitutes
the Pi's hardware serial and derives host/device MAC addresses for fields
present in the definition. Turn it off before loading if you need the file's
explicit serial/MAC values. Changing the toggle does not rewrite an already
loaded gadget. To start with it off:

```bash
gadgetapp --no_auto_serialnumber
```

## Status Tabs

| Tab | What it shows |
| --- | --- |
| Gadget | Summary of ConfigFS gadget definitions and attributes. |
| UDC State | Device controller attributes and connection state. |
| Systemd | Status of `gadget` and the `ttyGS0`/`ttyGS1` getty services, if present. |
| usb0, usb1, ... | `ifconfig` output for discovered USB network interfaces. |
| Each gadget name | Detailed ConfigFS tree for that definition. |

The selected view refreshes approximately once per second, with additional
updates from filesystem notifications. Tabs track added/removed definitions
and interfaces. The GUI displays network information but does not configure
DHCP/static addresses or test traffic. USB `configured` alone does not prove
the right host driver is bound or that IP networking works.

## Troubleshooting

- **No window:** inspect `sudo tail -n 60 /run/gadgetapp.log`. Startup diagnostics
  include the display environment; confirm `DISPLAY` and display authorization
  before changing permissions. Do not disable display access controls globally.
- **Cannot find any UDCs:** check `ls /sys/class/udc`, the boot overlay, and
  `libcomposite`. Correct boot configuration may require a reboot.
- **Not attached:** check the device port, cable, host power and connection.
  Loading a definition is separate from enabling it.
- **An action is unavailable:** select the relevant gadget and disable the
  currently enabled gadget before removing it or enabling another.
- **Missing interface details:** install `net-tools`; the network tabs call
  `ifconfig`. The active function need not be named `usb0`.

Do not use GUI/CLI mutations during an MCP-managed test or pending idle-probe
restore. Use [pigadget-mcp](README-GADGETMCP.md) as the sole controller for that
session so cleanup and restoration remain coordinated.


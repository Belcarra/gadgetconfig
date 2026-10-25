# USB Gadgets Through MCP

The separate [Belcarra/pigadget_mcp](https://github.com/Belcarra/pigadget_mcp)
project provides the `pigadget-mcp` service for
remote gadget control. It uses the installed `gadgetconfig` command and Linux
ConfigFS; `gadgetconfig` itself does not install an MCP endpoint or contain
the service implementation.

## How It Fits Together

```text
Agent or script -> MCP broker (optional) -> pigadget-mcp on the Pi
                                          -> gadgetconfig / ConfigFS / UDC
USB host       <--------------------------- Pi's device/OTG port
```

The management network and USB link are separate. Keep SSH/Ethernet/Wi-Fi
available while changing the gadget: the tested USB network can disconnect.
The service configures the Pi, not the USB host's driver or network settings.

## Install and Start

First install `gadgetconfig` and enable gadget hardware as described in the
[main README](../README.md). Then clone the separate service repository.
For a system-wide install where `/usr/local/bin/gadgetconfig` is available:

```bash
git clone git@github.com:Belcarra/pigadget_mcp.git
cd pigadget_mcp
sudo python3 -m pip install .
sudo pigadget-mcp-install-service --enable --start
sudo systemctl status pigadget-mcp
sudo journalctl -u pigadget-mcp -n 50 --no-pager
```

Use the service project's installation instructions if the OS requires a
virtual environment or an explicit externally-managed-Python override. The
supplied systemd unit runs `/usr/local/bin/pigadget-mcp` as root and listens
on `http://PI-ADDRESS:8000/mcp` using Streamable HTTP. A virtual-environment
installation must adjust the unit's executable path accordingly.

Root is needed to change gadget state. Restrict the endpoint to a trusted
private network/VPN with suitable firewall rules; it is not a public internet
API. Broker authentication does not automatically protect direct Pi access.

For inventory without starting a listener, run on the Pi:

```bash
sudo pigadget-mcp --json-inventory
sudo pigadget-mcp --json-status
```

## Configure a Routine Network Gadget

Call `gadget.inventory` first for service/toolset versions, Pi identity and
available protocols. `gadget.status` reports current gadget, UDC, interfaces,
DHCP and survey state. For a standalone gadget, call
`gadget.configure_protocol` with arguments such as:

```json
{
  "protocol": "eem",
  "vid": "1777",
  "pid": "0002",
  "ipv4": "192.168.188.2/29",
  "run_id": "example-eem-test"
}
```

Protocols are `eem`, `ecm`, `rndis`, and `ncm`; VID/PID are four hexadecimal
digits, optionally prefixed with `0x`. Use IDs appropriate for the intended
host driver. The default gadget name is `mcp_test`. Optional overrides include
`name`, `serial_number`, `manufacturer`, `product`, `qmult`, `dev_addr`, and
`host_addr`. This creates one configuration with one network function;
use a profile for composite or unusual descriptor arrangements.

The result includes the actual USB serial, interface and status. Compare the
serial with the host's current USB enumeration before testing, especially
with multiple Pis. Neither a successful call nor a remembered last-host
observation proves which laptop currently has the device attached.

## Static IPv4 or DHCP

- A CIDR such as `192.168.188.2/29` requests a static Pi-side address. Include
  the prefix length and configure a compatible USB-host address separately.
- `"ipv4": "dhcp"` (alias `"dhcpc"`) requests a real lease on the actual
  gadget `usbN`. It requires ISC `dhclient` and the service's approved hook.
  `dhcp_timeout` is 1-60 seconds, default 30.
- Omitting `ipv4` leaves addressing outside this operation; it does not imply
  that a working IP configuration will appear automatically.

DHCP results include the leased address/prefix and offered options. The hook
applies only the USB address, preserving management DNS/default routes.
Deliberate narrow `169.254` subnets such as `/29` are accepted; automatic `/16`
APIPA and overlaps with another interface are rejected. Install the service
project's USB-only NetworkManager policy to prevent competing automatic
profiles; do not change Ethernet/Wi-Fi management profiles.

The typed `network.dhcp_start`, `network.dhcp_status`, and `network.dhcp_stop`
tools also manage DHCP on an existing test gadget. A failed DHCP test must not
be reported as passed by silently substituting a static address.

## Finish or Change a Test

Use `gadget.soft_disconnect` / `gadget.soft_connect` for replug-style checks;
they retain the test. Use `gadget.unload` to finish: it releases managed DHCP,
disables the gadget and removes the definition. Unload before requesting a
different protocol. `gadget.disable` retains the disabled definition.

Enable optional idle-survey mode with `PIGADGET_MCP_SURVEY_IDLE=1` in
`/etc/pigadget-mcp.env`; restart the service when idle to apply it. This enables
a recognizable `gadget_probe` at startup, removes it for managed tests, and
schedules its return five seconds after unload/disable. Existing tests are
preserved on service restart. Without this option, no idle probe is restored.

Do not concurrently alter gadgets with the GUI or direct CLI while MCP owns a
test or restore timer. Failed configuration attempts cleanup and schedules
the probe when enabled; inspect cleanup errors before proceeding.

## Existing Profiles and Brokers

Advanced setups can use `gadget.configure_profile` with `profile`, optional
`name`, `static_ip`, and descriptor `overrides`. Profile paths must be in
approved directories, normally `/etc/gadgetservice` and the definitions
directories advertised by inventory. The loader accepts `#` and `//` comments,
as gadgetconfig does. Examples are in [`definitions/`](../definitions/); copy
required profiles onto the Pi rather than assuming installation copied every
source-tree asset.

In ContextForge, register the Pi URL under **MCP Servers / Gateways**, discover
its tools, then expose selected tools through a **Virtual Server**. This is
an admin step: the Pi service does not self-register. Clients authenticate to
the broker; broker-to-Pi access is a separate network/auth boundary.

After updates, check the reported version and refresh broker tools if the
interface changed. Agents/scripts own pairing, driver installation, traffic
tests and pass criteria. Gadget operations provide configuration and evidence,
not an overall driver-acceptance verdict.

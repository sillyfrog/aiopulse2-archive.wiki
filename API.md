A place to document the API as we figured things out. The documentation provided by Automate are available [here](https://github.com/sillyfrog/aiopulse2/issues/1).

# Connectivity

Connectivity to the hub is on TCP port 1487. The format is roughly the same as [v1 serial protocol](https://www.rolleaseacmeda.com/docs/default-source/us/smart-home-integration/serial-protocol/Serial_Protocol_PRGM_GL_v1_3pdf.pdf?sfvrsn=26).

The hub only supports one connection at a time. When connecting, any other existing connections are terminated.

Commands and responses start with a `!` and end with a `;`, new lines etc are ignored. After the `!`, the ID of the device is next, with `000` used to refer to the hub itself. Next following the action / type of data. See below for more details.

Much of this is documented by using the Pulse LINQ Control Utility.

# Commands

## Hub
Below is a table of known / useful commands for communicating with the Pulse 2 Hub.

| Query  | Format  | Response Format  | Eg Query  | Eg Response  | Comments |
|---|---|---|---|---|---|
| Hub Name  | `!000NAME?;` | `!000NAME{name};` | `!000NAME?;`  | `!000NAMEdefault;`  | Unsure how spaces and `;` are handled |
| Mac Address | `!000MAC?;` | `!000MAC{mac};`  | `!000MACc4:4f:33:aa:bb:cc;`  | The MAC address of the Hub (unsure if the WiFi and Ethernet share the same MAC, or which MAC address is selected).  |
| Serial Number | `!000SN?;` | `!000SN{serial};` | `!000SN?;`  | `!000SN1234567;`  | |
| Firmware Version | `!000FWV?;` | `!000FWV{version};` | `!000FWV?;` | `!000FWV010000;` | Format is assumed to be 2 digits per version section, eg, the example is v`1.0.0` |
| Device and Motor info | `!000v?;` | `!{id}v{type}{version};` - one for each device | `!000v?;` | `!BR1vB10;` or `!D55vD24;` | There is one response one per associated device, including the hub. See Device Info below for more information. |

## Device Info

Responses in the format `!{id}v{type}{version};` are providing information about the mentioned device (by `id`). This typically comes from a `!000v?;` query.

The `id` appears to be case insensitive, but it's recommended you always run it in upper case.

`type` is a single letter, currently known (best guess) types are:
| Letter | Type |
|---|---|
| A | AC motor |
| B | Hub
| C | Curtain motor |
| D | DC (battery?) motor |
| S | Socket |
| L | Lighting devices |

`version` is the version of the device (best guess)


## Voltage

A voltage request is made using the command `!{id}pVc?;`, however the response is unclear.

Below is a table of some responses, and the corresponding UI value. Note the UI in the App can take a few moments to update, so they are not the exact same second.

| Response | App Level |
|---|---|
| !Q46pVc01125,R62; | 51% |
| !S1SpVc01134,R6A; | 54% |
| !0R5pVc01131,R63; | 54% |
| !YQXpVc01130,R7E; | 54% |
| !YQXpVc01129,R81; | 54% |
| !YQXpVc01130,R81; | 54% |
| !YQXpVc01130,R7F; | 54% |
| !YQXpVc01129,R7F; | 54% |
| !35WpVc01143,R52; | 57% |
| !PF8pVc01149,R72; | 59% (charging) |
| !PF8pVc01153,R71; | 62% (charging) |
| !PF8pVc01156,R71; | |
| !PF8pVc01162,R7C; | 62% (charging) |
| !PF8pVc01196,R7D; | 73% (charging) |
| !PF8pVc01232,R7C; | 81% (charging) |
| !PF8pVc01246,R7B; | 86% (charging) |
| !PF8pVc01266,R7B; | 92% (charging) |

My best guess is the portion after the `pVc` to the `,` is the actual battery terminal voltage *100. But how that scales to a percentage is unclear (it does not appear to be a simple linear equation). My plan is to let one of the blinds go flat, and see what values that gives, while also continuing to record what happens when it gets to 100%.


This program was created by looking at network requests and preset files made by Dante Controller. Parsing the binary data from the network requests and their responses required some effort. Not all of the commands have been explored yet. All known commands will be documented here. As the official API for embedded devices isn't public information, most of this information is guesswork and will likely be wrong or unreliable.

Right now, I'm implementing this in python as an excuse to learn more about the language, but eventually this will be ported to others. The most likely second language is going to be JavaScript (node).

The initial efforts for this project was originally documented on a [gearspace discussion](https://gearspace.com/board/music-computers/1221989-dante-routing-without-dante-controller-possible.html). 

# mDNS services
Each device can be found using mDNS and filtering the service type to one of the following:

- _netaudio-cmc._udp
- _netaudio-dbc._udp
- _netaudio-arc._udp
- _netaudio-chan._udp

Most of these describe the device, but `_netaudio-chan._udp` describes individual channels. It isn't present on all hardware. The ports listed by each service are described [here](https://www.audinate.com/learning/faqs/which-network-ports-does-dante-use).

Some commmon examples of ports used are these:

- 24440 (Audio control, VIA)
- 24455 (Audio control, VIA)
- 4440 (Audio control)
- 4455 (Audio control)
- 8800 (Control & Monitoring)

The ports for routing are the audio control ones.

# Dante Controller presets

# General request/response format
## Sending a command
Using openbsd-netcat, this command will reset the device name. Get the port from the `_netaudio-arc._udp` service first.
```bash
echo '27ff000affff10010000' | xxd -r -p | nc -N -w1 -u 192.168.1.42 4440 | xxd      
00000000: 27ff 000a ffff 1001 0001                 ')........
```
Possibly all commands on this service start with the value "27". The next byte is always given as "29" by Dante Controller, but it actually is just a value that gets. Next is a null byte,  

| Position  | Example value | Purpose|
| --- | --- | --- |
| 0  | 27 | |
| 1  | 29 | Some kind of sequence ID or program identifier. The same value will be returned in the reply. |
| 2:3  | 000a | Double the length of the data being sent or returned. |
| 4:5 | ffff | Another sequence ID. This one is incremented for every request by Dante Controller. |
| 6:7 | 1001 | Unique command |
| 8: | 0001 | Command arguments. Can be any length. |

## Sequence numbers
## Command
## Arguments
## Length

# Receivers
## Paging results
## Add/remove channel subscriptions

# Transmitters
## Disabled channels
## Paging results
## Friendly channel names

# Device controls
## Settings
### Device name
### Channel name
### Encoding
### Gain level
### Latency
### Sample rate
## Reboot device
## Device information
## Channel count

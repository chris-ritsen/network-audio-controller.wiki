This program was created by looking at network requests and preset files made by Dante Controller. Parsing the binary data from the network requests and their responses required some effort. Not all of the commands have been explored yet. All known commands will be documented here. As the official API for embedded devices isn't public information, most of this information is guesswork and will likely be wrong or unreliable.

Right now, I'm implementing this in python as an excuse to learn more about the language, but eventually this will be ported to others. The most likely second language is going to be JavaScript (node).

The initial efforts for this project was originally documented on a [gearspace discussion](https://gearspace.com/board/music-computers/1221989-dante-routing-without-dante-controller-possible.html). 

# mDNS services
Each device can be found using mDNS and filtering the service type to one of the following:

- _netaudio-cmc._udp
- _netaudio-dbc._udp
- _netaudio-arc._udp
- _netaudio-chan._udp

# Dante Controller presets

# General request/response format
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

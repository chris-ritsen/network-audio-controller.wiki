#### List names and/or addresses of devices on the network
```
./network_audio_controller.py -l
avio-input-2
avio-output-2
avio-usb
avio-usb-2
avio-usb-3
dinet-tx-1
lx-dante
macbook

./network_audio_controller.py -a 
192.168.1.42
192.168.1.33
192.168.1.32
192.168.1.36
192.168.1.43
192.168.1.41
192.168.1.39
192.168.1.115

./network_audio_controller.py -la
avio-input-2 192.168.1.42
avio-output-2 192.168.1.33
avio-usb 192.168.1.32
avio-usb-2 192.168.1.36
avio-usb-3 192.168.1.43
dinet-tx-1 192.168.1.41
lx-dante 192.168.1.39
macbook 192.168.1.115
```

#### mDNS timeout
Use `-w` to set the mDNS timeout. If it's too short, there won't be enough time to find all of the devices. Setting it to a very long value will allow monitoring of device name changes or otherwise appearing/disappearing from the network.

```
./network_audio_controller.py -l -w 0.01
avio-usb-2
avio-usb-3
dinet-tx-1
```

#### List channel volume levels
The command used to get the volume levels isn't supported on all Dante devices. If available, the volume levels will be shown with the channels name and number.  Lower values are louder, with 1 being the lowest possible value. A value of 254 indicates no signal (even if it is subscribed to something). 
```
./network_audio_controller.py --list-volume -d lx-dante -la --list-rx
8 devices found
lx-dante 192.168.1.39
Rx channels:
1:01
2:02
…
8:08
9:09 [127]
10:10 [148]

./network_audio_controller.py --list-volume -la  --list-rx --list-tx -d ad4d    
10 devices found                                                            
ad4d 192.168.1.37
Rx channels:
1:Rx Listen [58]
Tx channels:
1:01
2:02 [58]
```

#### Find the name of a device by network address
```
./network_audio_controller.py -l -d 192.168.1.39
lx-dante
```

#### Identify a device
This flashes a red LED on the network port, if the device supports this.
```
./network_audio_controller.py -d 192.168.1.42 --identify
8 devices found
Identifying avio-input-2 192.168.1.42
```

#### Listing channels
```
./network_audio_controller.py -d avio-usb-3 -l --list-tx --list-rx
avio-usb-3
1:Left
2:Right
1:Left
2:Right
```

#### Listing subscriptions
```
./network_audio_controller.py --list-subscriptions -d 192.168.1.43
Left@avio-usb-3 -> 13@lx-dante
Right@avio-usb-3 -> 13@lx-dante
```

#### Remove a subscription
```
./network_audio_controller.py -d lx-dante --remove-subscription='100'

./network_audio_controller.py -d lx-dante --list-subscriptions
…
99@lx-dante -> 99@lx-dante
101@lx-dante -> 101@lx-dante
…
```

#### Add a subscription
If `--tx-device-name` is not specified, the same device as the one targeted by `-d` will be used.
Nothing stops you from making invalid connections that would normally be prohibited by Dante Controller's interface.

```
./network_audio_controller.py -d lx-dante --add-subscription='100' --tx-channel-name='100' --tx-device-name='lx-dante'

./network_audio_controller.py -d lx-dante --list-subscriptions
…
99@lx-dante -> 99@lx-dante
100@lx-dante -> 100@lx-dante
101@lx-dante -> 101@lx-dante
…
```

#### List device sample rate
```
./network_audio_controller.py -l --list-sample-rate
avio-usb
48000
lx-dante
192000
```

#### Set the sample rate
Specify the value in Hz.
- 44100
- 48000
- 88200
- 96000
- 176400
- 192000
```
./network_audio_controller.py -d a32 --set-sample-rate 48000
Setting sample rate of a32 192.168.1.34 to 48000

./network_audio_controller.py -d a32 --set-sample-rate 192000
Setting sample rate of a32 192.168.1.34 to 192000
```

#### Changing a channel name
```
./network_audio_controller.py -d avio-usb-3 --channel-type=rx --set-channel-name='Output 1' --channel-number 1
Setting name of rx channel 1 for avio-usb-3 192.168.1.43 to Output 1

./network_audio_controller.py -d avio-usb-3 --list-rx
1:Output 1
2:Right

./network_audio_controller.py -d avio-usb-3 --channel-type=rx --reset-channel-name --channel-number 1
Resetting name of rx channel 1 for avio-usb-3 192.168.1.43

./network_audio_controller.py -d avio-usb-3 --list-rx
1:Left
2:Right
```

#### Changing the device name

```
./network_audio_controller.py --set-device-name 'DI box' -d 192.168.1.41
Setting device name for dinet-tx-1 192.168.1.41 to DI box

./network_audio_controller.py -l -d 192.168.1.41
DI box

./network_audio_controller.py --reset-device-name -d 192.168.1.41
Resetting device name for DI box 192.168.1.41

./network_audio_controller.py -l -d 192.168.1.41
DiNET-TX-8031d3
```

#### Set the device latency
Use a float representing the value in milliseconds. Custom values that don't appear in Dante Controller's interface seem to be allowed but will display a warning.
```
./network_audio_controller.py -d a32 --set-latency='0.25'
Setting latency of a32 to 0.25

./network_audio_controller.py -d a32 --set-latency='10'
Setting latency of a32 to 10.0
```

#### Set the device encoding
- 16
- 24
- 32

```
./network_audio_controller.py -d lx-dante --set-encoding 32
Setting encoding of lx-dante 192.168.1.39 to 32
```

#### Set AVIO gain level
This only works with [Audinate AVIO](https://www.audinate.com/products/devices/dante-avio) analog input or output devices.

AVIO Input devices have these levels:
- 1: +24 dBu
- 2: +4dBu
- 3: +0 dBu
- 4: 0 dBV
- 5: -10 dBV

AVIO Output devices have these levels:
- 1: +18 dBu
- 2: +4 dBu
- 3: +0 dBu
- 4: 0 dBV
- 5: -10 dBV

```
./network_audio_controller.py --channel-number 1 --set-gain-level 5 -d avio-input-2
Setting gain level of avio-input-2 192.168.1.42 to -10 dBV on channel 1

./network_audio_controller.py --channel-number 1 --set-gain-level 1 -d avio-output-2
Setting gain level of avio-output-2 192.168.1.33 to +18 dBu on channel 1
```

#### JSON output
```
./network_audio_controller.py --json -d avio-usb
{
  "ipv4": "192.168.1.32",
  "mac_address": "001dc1fffe50368b",
  "manufacturer": "Audinate",
  "name": "avio-usb",
  "receivers": {
    "1": {
      "name": "playback_1",
      "number": 1
    },
    "2": {
      "name": "playback_2",
      "number": 2
    }
  },
  "sample_rate": 48000,
  "server_name": "AVIOUSB-50368b.local.",
  "services": {
    "avio-usb._netaudio-arc._udp.local.": {
      "name": "avio-usb._netaudio-arc._udp.local.",
      "port": 4440,
      "properties": {
        "arcp_vers": "2.7.41",
        "arcp_min": "0.2.4",
        "router_vers": "4.0.2",
        "router_info": "DIOUSB",
        "mf": "Audinate",
        "model": "DIOUSB"
      },
      "type": "_netaudio-arc._udp.local."
    },
    "avio-usb._netaudio-dbc._udp.local.": {
      "name": "avio-usb._netaudio-dbc._udp.local.",
      "port": 4455,
      "properties": {},
      "type": "_netaudio-dbc._udp.local."
    },
    "avio-usb._netaudio-cmc._udp.local.": {
      "name": "avio-usb._netaudio-cmc._udp.local.",
      "port": 8800,
      "properties": {
        "id": "001dc1fffe50368b",
        "process": "0",
        "cmcp_vers": "1.2.0",
        "cmcp_min": "1.0.0",
        "server_vers": "4.0.2",
        "channels": "0x6000004d",
        "mf": "Audinate",
        "model": "DIOUSB"
      },
      "type": "_netaudio-cmc._udp.local."
    }
  },
  "subscriptions": [
    [
      "playback_1@avio-usb",
      "13@lx-dante"
    ],
    [
      "playback_2@avio-usb",
      "13@lx-dante"
    ]
  ],
  "transmitters": {
    "1": {
      "name": "Left",
      "number": 1
    },
    "2": {
      "name": "Right",
      "number": 2
    }
  }
}
```
#### List names of devices on the network
```
./network_audio_controller.py -l
avio-usb
avio-usb-2
avio-usb-3
dinet-tx-1
lx-dante
macbook
```

##### mDNS timeout
Use `-w` to set the mDNS timeout. If it's too short, there won't be enough time to find all of the devices. Setting it to a very long value will allow monitoring of device name changes or otherwise appearing/disappearing from the network.

```
./network_audio_controller.py -l -w 0.01
avio-usb-2
avio-usb-3
dinet-tx-1
```

##### Find the name of a device by network address
```
./network_audio_controller.py -l -d 192.168.1.39
lx-dante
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
If `--tx-device-name` is not specified, the same device as the one targetted by `-d` will be used. 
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

#### Changing a channel name
```
./network_audio_controller.py -d avio-usb-3 --channel-type=rx --set-channel-name='Output 1' --channel-number 1
Setting name of rx channel 1 for "avio-usb-3" 192.168.1.43 to Output 1

./network_audio_controller.py -d avio-usb-3 --list-rx                                               
1:Output 1
2:Right

./network_audio_controller.py -d avio-usb-3 --channel-type=rx --reset-channel-name --channel-number 1 
Resetting name of rx channel 1 for "avio-usb-3" 192.168.1.43

./network_audio_controller.py -d avio-usb-3 --list-rx                                                   
1:Left
2:Right
```

#### Changing the device name

```
./network_audio_controller.py --set-device-name 'DI box' -d 192.168.1.41 
Setting device name for "dinet-tx-1" 192.168.1.41 to DI box

./network_audio_controller.py -l -d 192.168.1.41                        
DI box

./network_audio_controller.py --reset-device-name -d 192.168.1.41 
Resetting device name for "DI box" 192.168.1.41

./network_audio_controller.py -l -d 192.168.1.41                 
DiNET-TX-8031d3
```

#### JSON output
```
./network_audio_controller.py -d avio-usb-3 -l --list-tx --list-rx --json
{
  "avio-usb-3._netaudio-arc._udp.local.": {
    "ipv4": "192.168.1.43",
    "name": "avio-usb-3",
    "receivers": {
      "1": "Left",
      "2": "Right"
    },
    "subscriptions": [
      [
        "Left@avio-usb-3",
        "13@lx-dante"
      ],
      [
        "Right@avio-usb-3",
        "13@lx-dante"
      ]
    ],
    "transmitters": [
      {
        "name": "Left",
        "number": 1
      },
      {
        "name": "Right",
        "number": 2
      }
    ]
  }
}
```
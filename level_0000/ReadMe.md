# Level 0000: Hello Manual

**Goal:** Read manual,prompt or search on Google how to send "Hello World" to the port 2501 for UDP or 2503 for Websocket.

If you are here it means that you downloaded the game Code Lab TV.   
You are ready learn by practicing code in your favorite coding language.   

You could be learning  C#, Rust, Python, C++...   
Could be in a game engine like Unity, Godot, Unreal Engine...   
The idea is the same.   

To play the game we will try to speak the same language: bit and bytes.    
We do that by using UDP message

To do that, you need a code that send a message to a IP Address and a port.   
They are display on the screen of the game.

The IPV4 is some number that represent your phone or your computer on the network of your home/school.
The Port is a number on you computer that redirect message to an application.


**AI Prompt:**
```
How in the language  [insert your language] can I send UDP message to this IPV4 and port address 192.168.x.x port 2501.
The message to send is "Hello World" in UTF-8
```

You can have hint by looking in the code folder, if you need sample.

Ping me on Discord if your language is not there:
- https://discord.gg/uKwNN2ECJH

(If you language or game engine support UDP or Websocket client you can play the game.)

----------------

## UDP Learner

To Add.


----------------

## Websocket Learner

To Add.








# Solution


In Python:
``` py
import socket
import sys

target_ip = "192.168.178.66"
message = "Hello World".encode("utf-8")

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
	sock.sendto(message, (target_ip, 2501))
````

In Godot:
``` gdscript
class_name CodeLabSendUdpMessageAtStart
extends Node

@export var target_ip: String = "192.168.178.66"
@export var port: int = 2501
@export var message: String = "Hello World"

var _sock: PacketPeerUDP

func _ready() -> void:
    _send_message()

func _send_message() -> void:
    _sock = PacketPeerUDP.new()
    # Start a new UDP transfer to target_ip:port (no bind needed for sending).
    var err: int = _sock.connect_to_host(target_ip, port)
    if err != OK:
        push_error("Failed to connect UDP socket to %s:%d (error %d)" % [target_ip, port, err])
        return

    var bytes: PackedByteArray = message.to_utf8_buffer()
    err = _sock.put_packet(bytes)
    if err != OK:
        push_error("Failed to send UDP packet to %s:%d (error %d)" % [target_ip, port, err])
    else:
        print("Sent %d bytes to %s:%d: %s" % [bytes.size(), target_ip, port, message])

    # Optional: close once we're done. Comment out if you plan to send more packets.
    _sock.close()
```










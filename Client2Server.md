# Client-To-Server Messages

## Purpose

The client to server packets are how the client informs the server of how a player is moving, what weapon they are using, what their name is, what their skin is, and other client settings.

## Structure

### Header

1. Sequence Number Long (4 bytes) This is the packet sequence number.  Each packet from the client has a sequence number one higher than the previous packet.  [[More info on sequence numbers|SequenceNums]]
1. Last Received Sequence Number Long (4 bytes) This is the sequence number of the packet the client last received from the server.  It lets the server know whether or not its last transmission was heard.
1. QPort Short (2 bytes) This is the unique ID value that is chosen by the client in order to deal with things like proxies and firewalls.
1. Variable Message Data The message data contains one (or possibly more) client message.  The section below has more information on client messages.

### Client-To-Server Message Types

There are 5 different message types that client sends to the server.  This sample code shows how to parse the message data of a client packet.  Each message has one byte to identify what message it is, and then the corresponding data for that message (if applicable).  This chart lists all the message types on their corresponding ID numbers.  Follow the link specified by each message name for more information about that particular message.


Message ID

Message Name

0x00 CLC_BAD
0x01 CLC_NOP
0x02 CLC_MOVE
0x03 CLC_USERINFO
0x04 CLC_STRINGCMD

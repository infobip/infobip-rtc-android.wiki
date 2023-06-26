- [`Long getRoundTripTime()`](#get-round-trip-time)
- [`String getCodec()`](#get-codec)
- [`long getBytesSent()`](#get-bytes-sent)
- [`long getPacketsSent()`](#get-packets-sent)
- [`long getRetransmittedBytesSent()`](#get-retransmitted-bytes-sent)
- [`long getRetransmittedPacketsSent()`](#get-retransmitted-packets-sent)
- [`long getBytesReceived()`](#get-bytes-received)
- [`int getJitter()`](#get-jitter)
- [`int getPacketsLost()`](#get-packets-lost)
- [`long getPacketsReceived()`](#get-packets-received)

\
\
<a name="get-round-trip-time"></a>

## `getRoundTripTime()`

### Description

Returns the round trip time of the corresponding call. It refers to the time, measured in milliseconds, it takes for a 
network packet to travel from the sender to the receiver and back.

### Arguments

- `none`

### Returns

- [`Long`](https://developer.android.com/reference/java/lang/Long) - Value of the `roundTripTime` field.

\
\
<a name="get-codec"></a>

## `getCodec()`

### Description

Returns the codec being used for encoding and decoding media streams in the corresponding call.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `codec` field.

\
\
<a name="get-bytes-sent"></a>

## `getBytesSent()`

### Description

Returns the bytes sent metric of the corresponding call. It refers to the amount of data, measured in bytes, that is 
transmitted from the sender's end during a specific time interval.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - Value of the `bytesSent` field.

\
\
<a name="get-packets-sent"></a>

## `getPacketsSent()`

### Description

Returns the packets sent metric of the corresponding call. It refers to the number of network packets transmitted from 
the sender's end during a specific time interval.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - Value of the `packetsSent` field.

\
\
<a name="get-retransmitted-bytes-sent"></a>

## `getRetransmittedBytesSent()`

### Description

Returns the retransmitted bytes sent metric of the corresponding call. It refers to the amount of data, measured in bytes, 
that is retransmitted from the sender's end during a specific time interval.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - Value of the `retransmittedBytesSent` field.

\
\
<a name="get-retransmitted-packets-sent"></a>

## `getRetransmittedPacketsSent()`

### Description

Returns the retransmitted packets sent metric of the corresponding call. It refers to the number of network packets
retransmitted from the sender's end during a specific time interval.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - Value of the `retransmittedPacketsSent` field.

\
\
<a name="get-bytes-received"></a>

## `getBytesReceived()`

### Description

Returns the bytes received metric of the corresponding call. It refers to the amount of data, measured in bytes, that is 
received at the receiver's end during a specific time interval.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - Value of the `bytesReceived` field.

\
\
<a name="get-jitter"></a>

## `getJitter()`

### Description

Returns the jitter of the corresponding call. It refers to the deviation in the arrival time of packets during transmission, 
measured in milliseconds.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - Value of the `jitter` field.

\
\
<a name="get-packets-lost"></a>

## `getPacketsLost()`

### Description

Returns the packets lost metric of the corresponding call. It refers to the number of network packets that are lost
during transmission from the sender's end to the receiver's end.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - Value of the `packetsLost` field.

\
\
<a name="get-packets-received"></a>

## `getPacketsReceived()`

### Description

Returns the packets received metric of the corresponding call. It refers to the number of network packets received at 
the receiver's end during a specific time interval.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - Value of the `packetsReceived` field.
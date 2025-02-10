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

Getter for the `roundTripTime` field.

### Arguments

- `none`

### Returns

- [`Long`](https://developer.android.com/reference/java/lang/Long) - The value of the `roundTripTime` field, which
  represents the time (in milliseconds) it takes for a network packet to travel from the sender to the receiver and
  back.

\
\
<a name="get-codec"></a>

## `getCodec()`

### Description

Getter for the `codec` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `codec` field, which
  represents the codec used for encoding and decoding media streams in the call.

\
\
<a name="get-bytes-sent"></a>

## `getBytesSent()`

### Description

Getter for the `bytesSent` field.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - The value of the `bytesSent` field, which
  represents the total bytes transmitted from the sender during the call.

\
\
<a name="get-packets-sent"></a>

## `getPacketsSent()`

### Description

Getter for the `packetsSent` field.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - The value of the `packetsSent` field, which
  represents the total packets transmitted from the sender during the call.

\
\
<a name="get-retransmitted-bytes-sent"></a>

## `getRetransmittedBytesSent()`

### Description

Getter for the `retransmittedBytesSent` field.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - The value of the `retransmittedBytesSent` field,
  which represents the total bytes retransmitted by the sender during the call.

\
\
<a name="get-retransmitted-packets-sent"></a>

## `getRetransmittedPacketsSent()`

### Description

Getter for the `retransmittedPacketsSent` field.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - The value of the `retransmittedPacketsSent` field,
  which represents the total packets retransmitted by the sender during the call.

\
\
<a name="get-bytes-received"></a>

## `getBytesReceived()`

### Description

Getter for the `bytesReceived` field.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - The value of the `bytesReceived` field, which
  represents the total bytes received by the receiver during the call.

\
\
<a name="get-jitter"></a>

## `getJitter()`

### Description

Getter for the `jitter` field.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The value of the `jitter` field, which represents
  the deviation (in milliseconds) in the arrival time of packets during transmission.

\
\
<a name="get-packets-lost"></a>

## `getPacketsLost()`

### Description

Getter for the `packetsLost` field.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The value of the `packetsLost` field, which
  represents the total packets lost during transmission.

\
\
<a name="get-packets-received"></a>

## `getPacketsReceived()`

### Description

Getter for the `packetsReceived` field.

### Arguments

- `none`

### Returns

- [`long`](https://developer.android.com/reference/java/lang/Long) - The value of the `packetsReceived` field, which
  represents the total packets received by the receiver during the call.

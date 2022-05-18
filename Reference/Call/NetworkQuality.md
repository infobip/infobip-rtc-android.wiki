## `enum NetworkQuality`

- [`BAD`](#bad)
- [`POOR`](#poor)
- [`FAIR`](#fair)
- [`GOOD`](#good)
- [`EXCELLENT`](#excellent)
- [`int getScore()`](#getScore)
\
\
<a name="bad"></a>

### `BAD`

#### Description

The lowest value network quality can have. The score value of this enum member is 1.
\
\
<a name="poor"></a>

### `POOR`

#### Description

The score value of this enum member is 2.
\
\
<a name="fair"></a>

### `FAIR`

#### Description

The score value of this enum member is 3.
\
\
<a name="good"></a>

### `GOOD`

#### Description

The score value of this enum member is 4.
\
\
<a name="excellent"></a>

### `EXCELLENT`

#### Description

The highest value network quality can have. The score value of this enum member is 5.

<a name="getScore"></a>

### `getScore()`

#### Description

Get the score value for the certain enum member

### Arguments

none

### Returns

[`int`](https://developer.android.com/reference/java/lang/Integer) - Score value from 1 to 5 depending on the enum value

### Example

```java
NetworkQuality networkQuality = NetworkQuality.GOOD;
Log.d("WebRTC", networkQuality.getScore());
```

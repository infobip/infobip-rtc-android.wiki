- [`static WhatsAppDestination phoneNumber(String phoneNumber)`](#phone-number)
- [`static WhatsAppDestination bsuid(String bsuid)`](#bsuid)
- [`String getPhoneNumber()`](#get-phone-number)
- [`String getBsuid()`](#get-bsuid)

\
\
<a name="phone-number"></a>

## `phoneNumber(phoneNumber)`

### Description

Creates a WhatsApp destination identified by a phone number. It is used in the
[`CallWhatsAppRequest`](./CallWhatsAppRequest).

### Arguments

- `phoneNumber`: [`String`](https://developer.android.com/reference/java/lang/String) - Phone number to call. It may
  start with an optional `+` and must contain only digits afterwards.

### Returns

- [`WhatsAppDestination`](./WhatsAppDestination) - Instance of the `WhatsAppDestination`.

### Example

```java
WhatsAppDestination destination = WhatsAppDestination.phoneNumber("41727620397");
```

\
\
<a name="bsuid"></a>

## `bsuid(bsuid)`

### Description

Creates a WhatsApp destination identified by a WhatsApp Business-Scoped User ID (BSUID). It is used in the
[`CallWhatsAppRequest`](./CallWhatsAppRequest).

### Arguments

- `bsuid`: [`String`](https://developer.android.com/reference/java/lang/String) - BSUID to call. It consists of a
  two-letter uppercase country code, a dot, an optional `ENT.` segment and 1 to 128 alphanumeric characters
  (e.g. `US.13491208655302741918`).

### Returns

- [`WhatsAppDestination`](./WhatsAppDestination) - Instance of the `WhatsAppDestination`.

### Example

```java
WhatsAppDestination destination = WhatsAppDestination.bsuid("US.13491208655302741918");
```

\
\
<a name="get-phone-number"></a>

## `getPhoneNumber()`

### Description

Getter for the `phoneNumber` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The phone number of the destination, or `null`
  if the destination is identified by a BSUID.

### Example

```java
String phoneNumber = destination.getPhoneNumber();
```

\
\
<a name="get-bsuid"></a>

## `getBsuid()`

### Description

Getter for the `bsuid` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The BSUID of the destination, or `null` if the
  destination is identified by a phone number.

### Example

```java
String bsuid = destination.getBsuid();
```

- [`String getId()`](#get-id)
- [`Date getDate()`](#get-date)
- [`boolean isDelivered()`](#is-delivered)

\
\
<a name="get-id"></a>

## `getId()`

### Description

Getter for the `id` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `id` field representing a unique
  text identifier.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextDelivered(TextDeliveredEvent textDeliveredEvent) {
        String id = textDeliveredEvent.getId();
    }
});
```

\
\
<a name="get-date"></a>

## `getDate()`

### Description

Getter for the `date` field.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Value of the `date` field representing the time
  which the text has been delivered at.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextDelivered(TextDeliveredEvent textDeliveredEvent) {
        Date date = textDeliveredEvent.getDate();
    }
});
```

\
\
<a name="is-delivered"></a>

## `isDelivered()`

### Description

Getter for the `delivered` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `delivered` field representing
  the delivery status of the text. If `true`, the text has been delivered successfully.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextDelivered(TextDeliveredEvent textDeliveredEvent) {
        boolean isDelivered = textDeliveredEvent.isDelivered();
    }
});
```
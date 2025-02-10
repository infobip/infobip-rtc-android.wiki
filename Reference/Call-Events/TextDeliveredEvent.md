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

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `id` field, which represents a
  unique text identifier.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextDelivered(TextDeliveredEvent textDeliveredEvent) {
        String id = textDeliveredEvent.getId();
    }
};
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

- [`Date`](https://developer.android.com/reference/java/util/Date) - The value of the `date` field, which represents the
  time when the text was delivered.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextDelivered(TextDeliveredEvent textDeliveredEvent) {
        Date date = textDeliveredEvent.getDate();
    }
};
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

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `delivered` field, which
  represents the delivery status of the text. If `true`, the text has been delivered successfully.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextDelivered(TextDeliveredEvent textDeliveredEvent) {
        boolean isDelivered = textDeliveredEvent.isDelivered();
    }
};
```

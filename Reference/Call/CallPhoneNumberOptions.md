- [`static CallPhoneNumberOptions.Builder builder()`](#builder)
- [`String getFrom()`](#getFrom)
- [`RecordingOptions getRecordingOptions()`](#getRecordingOptions)

<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `CallPhoneNumberOptions`.

### Arguments

none

### Returns

[`CallPhoneNumberOptions.Builder`](./CallPhoneNumberOptions) - instance of builder.

### Example

```java
CallPhoneNumberOptions.Builder builder = CallPhoneNumberOptions.builder();
CallPhoneNumberOptions callPhoneNumberOptions = builder.from("33755531044").build();
```

\
\
<a name="getFrom"></a>

## `getFrom()`

### Description

Getter for `from` field.

### Arguments

none

### Returns

[`String`](https://developer.android.com/reference/java/lang/String) - value of `from` field.

### Example

```java
String from = CallPhoneNumberOptions.builder().from("33755531044").build().getFrom();
```

\
\
<a name="getRecordingOptions"></a>

## `getRecordingOptions()`

### Description

Getter for `recordingOptions` field.

### Arguments

none

### Returns

[`RecordingOptions`](./RecordingOptions) - value of `recordingOptions` field.

### Example

```java
RecordingOptions recOptions = RecordingOptions.builder().audio(true).video(true).build();
RecordingOptions recordingOptions = CallPhoneNumberOptions.builder().recordingOptions(recOptions).build().getRecordingOptions();
```

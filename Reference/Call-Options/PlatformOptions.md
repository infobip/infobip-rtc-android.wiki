- [`static PlatformOptions.Builder builder()`](#builder)
- [`String getApplicationId()`](#get-application-id)
- [`String getEntityId()`](#get-entity-id)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `PlatformOptions`.

### Arguments

- `none`

### Returns

- [`PlatformOptions.Builder`](./PlatformOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions.Builder builder = PlatformOptions.builder();
```

\
\
<a name="get-application-id"></a>

## `getApplicationId()`

### Description

Getter for the `applicationId` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of
  the `applicationId` field representing the identifier of the application that the call should be associated with.

### Example

```java
PlatformOptions platformOptions = PlatformOptions.builder().applicationId("my-application-id").build();
String applicationId = platformOptions.getApplicationId();
```

\
\
<a name="get-entity-id"></a>

## `getEntityId()`

### Description

Getter for the `entityId` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of
  the `entityId` field representing the identifier of the entity that the call should be associated with.

### Example

```java
PlatformOptions platformOptions = PlatformOptions.builder().entityId("my-entity-id").build();
String entityId = platformOptions.getEntityId();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder applicationId(String applicationId)`](#builder-application-id)
- [`Builder entityId(String entityId)`](#builder-entity-id)
- [`ApplicationCallOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-application-id"></a>

## `applicationId(applicationId)`

### Description

Setter for the `applicationId` field.

### Arguments

- `applicationId`: [`String`](https://developer.android.com/reference/java/lang/String) - Value representing the
  identifier of the application that the call should be associated with.

### Returns

- [`PlatformOptions.Builder`](./PlatformOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions.Builder platformOptionsBuilder = PlatformOptions.builder().applicationId("my-application-id");
```

\
\
<a name="builder-entity-id"></a>

## `entityId(entityId)`

### Description

Setter for the `entityId` field.

### Arguments

- `entityId`: [`String`](https://developer.android.com/reference/java/lang/String) - Value representing the
  identifier of the entity that the call should be associated with.

### Returns

- [`PlatformOptions.Builder`](./PlatformOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions.Builder platformOptionsBuilder = PlatformOptions.builder().entityId("my-entity-id");
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `PlatformOptions`.

### Arguments

- `none`

### Returns

- [`PlatformOptions`](./PlatformOptions) - Instance of the `PlatformOptions`.

### Example

```java
PlatformOptions.Builder platformOptionsBuilder = PlatformOptions.builder();
PlatformOptions platformOptions = platformOptionsBuilder.build();
```

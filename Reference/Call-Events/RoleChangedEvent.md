- [`Role getRole()`](#get-role)

\
\
<a name="get-role"></a>

## `getRole()`

### Description

Getter for the `role` field.

### Arguments

- `none`

### Returns

- [`Role`](./Role) - The value of the `role` field, which represents the new role that has been assigned to the local 
  participant.

### Example

```java
ApplicationCallEventListener applicationCallEventListener = new DefaultApplicationCallEventListener() {
    @Override
    public void onRoleChanged(RoleChangedEvent roleChangedEvent) {
        Role role = roleChangedEvent.getRole();
    }
};
```

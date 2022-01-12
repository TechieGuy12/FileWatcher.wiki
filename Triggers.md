#

The `<triggers>` element contains the changes that will trigger the functionality for a watch. The valid trigger values are as follows:

| Trigger| Description |
| --------- | ----------- |
| Create | A file or folder is created. |
| Change | A file or folder is modified. |
| Rename | A file or folder is renamed. |
| Delete | A file or folder is deleted. |
> **Note:** The trigger names are case-sensitive.

Each of the triggers are specified in a `<trigger>` child element within the `<triggers>` element.

## Examples

A function is performed when a file or folder is created:

```xml
<triggers>
    <trigger>Create</trigger>
</triggers>
```

A function is performed when a file or folder is created or modified:

```xml
<triggers>
    <trigger>Create</trigger>
    <trigger>Change</trigger>
</triggers>
```

Perform a function when any change is detected in a path:

```xml
<triggers>
    <trigger>Create</trigger>
    <trigger>Change</trigger>
    <trigger>Rename</trigger>
    <trigger>Delete</trigger>
</triggers>
```

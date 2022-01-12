#

Specific functions for a [[watch|Watch]] that require specifying a path can make use of placeholders to provide dynamic file or folder locations. The valid placeholders are outlined in the table below.

| Placholder| Description |
| --------- | ----------- |
| [exactpath] | The full path of the changed file, including the watch path. |
| [fullpath] | The full path of the changed file, excluding the watch path. |
| [path] | The path of the changed file without the watch path and the file |
| [file] | The name of the changed file with the extension. |
| [filename] | The name of the changed file without the extension. |
| [extension] | The extension of the changed file. |

## Examples

For the file, `C:\Temp\Documents\test.doc`, with the watch path of `C:\Temp`, the value of the placeholders are as follows:

| Placholder| Value|
| --------- | ----------- |
| [exactpath] | `C:\Temp\Documents\test.doc` |
| [fullpath] | `Documents\test.doc` |
| [path] | `Documents` |
| [file] | `test.doc` |
| [filename] | `test` |
| [extension] | `.doc` |

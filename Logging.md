#

Any messages or errors that happen within File Watcher are written to a log file. If you would like to provide more specific information about the log file, you can specify it in the configuration file using the `<logging>` element within the `<watches>` element.

## Elements

| Element| Description |
| --------- | ----------- |
| path | The full path to the log file. Default `%TEMP%\fw.log`. |
| size | The maximum size of the log file in megabytes before the log file is rolled over to a new file. Default: 5. |
| number | The number of log files to retain. Default: 10. |

All the elements listed above are optional, and if no logging elements are specified, the `<logging>` element can be omitted entirely from the configuration file.

## Examples

Create the log file in `C:\Temp\filewatcher.log`:

```xml
<watches>
    <logging>
        <path>C:\Temp\filewatcher.log</path>
    </logging>
</watches>

```

Create the log file in `C:\Temp\filewatcher.log`, and limit the log file to 2 MB:

```xml
<watches>
    <logging>
        <path>C:\Temp\filewatcher.log</path>
        <size>2</size>
    </logging>
</watches>
```

Create the log file in `C:\Temp\filewatcher.log`, limit the log file to 2 MB, and retain 5 log files:

```xml
<watches>
    <logging>
        <path>C:\Temp\filewatcher.log</path>
        <size>2</size>
        <number>5</number>
    </logging>
</watches>
```

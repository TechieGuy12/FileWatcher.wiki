Patterns are used to specify files and folders to include or exclude from a [[watch|Watch]] path. By using the [[filters|Filters]] element along with the patterns, you can specify which files to include in the watch. Using patterns with the [[exclusion|Exclusion]] element, you can exclude files from a watch.

The patterns is not a specific element within the configuration file. You specify patterns to control how FileWatcher will work with files and folders that are changed. There are four patterns that can be specified:
| Pattern| Description |
| --------- | ----------- |
| Exact | Specify the exact file or folder. |
| Contains | The file or folder contains a string value. |
| File Mask | Using the traditional file mask specification, such as \*.txt. |
| Regular Expression | Using a regular expression to provided more granular matching. |

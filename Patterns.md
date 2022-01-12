#

Patterns are used to specify files and folders to include or exclude from a [[watch|Watch]] path. By using the [[filters|Filters]] element along with the patterns, you can specify which files to include in the watch. Using patterns with the [[exclusion|Exclusion]] element, you can exclude files from a watch.

The patterns is not a specific element within the configuration file. You specify patterns to control how FileWatcher will work with files and folders that are changed. There are four patterns that can be specified:

| Pattern| Description |
| --------- | ----------- |
| Exact | Specify the exact file or folder. |
| Contains | The file or folder contains a string value. |
| File Mask | Using the traditional file mask specification, such as \*.txt. |
| Regular Expression | Using a regular expression to provided more granular matching. |

## File Masks

A file mask is used to on command line to search for multiple files of the same time, or similar names. In terms of pattern matching, it performs the same function.

You can use different file masks to match a specific pattern. To lookup valid files masks, look for DOS file masks.

### Examples

All files:

```text
*.*
```

All files ending with a `.doc` extension:

```text
*.doc
```

All files that have `test` in the name:

```text
test.*
```

## Regular Expression

Regular expressions allow you to search for string values using a series of special characters. A regular expression pattern can be simple or complex, but provides tremendous control over searching for strings within other strings.

For FileWatcher, you can create and test regular expressions at the [Regex Storm .Net](http://regexstorm.net/tester) site.

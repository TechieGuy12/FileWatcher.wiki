Notifications allows FileWatcher to send out an API request to an endpoint once a change has occurred.

## Elements
To send a notification request to an endpoint, the following information can be specified:

| Element | Description |
| --------- | ----------- |
| url | The URL to connect to for the notification. |
| method | The HTTP method to use for the request. Default: POST |
| triggers | The triggers for the notification.<br />For more information, see [[Triggers]]. |
| data | Data to send for the request. |

### URL
This is the valid URL to the endpoint and is specified using the `<url>` element.

### Method
The `<method>` element specifies the HTTP method used in the request to the endpoint. The valid values are:
| Method |
| --------- |
| POST |
| GET |
| PUT |
| DELETE |
>**Notes:** The method names are case-sensitive, so they must be added to the configuration file exactly as shown in the table above.

The default value for the `<method>` element is `POST`.
### Triggers
Information about the valid triggers, can be found on the [[Triggers]] page.

### Data
The `<data>` element contains information that is sent to the endpoint. This element contains the `<headers>`, `<body>`, and `<type>` child elements to provide details about the data sent with the request.
#### Headers
The `<headers>` element allows you to specify various headers to include in the request. Each header is specified within a `<header>` child element, and contains a `<name>` and `<value>` pair of elements. For example:
```xml
<headers>
    <header>
        <name>HeaderName</name>
        <value>HeaderValue</value>
    </header>
</headers>
```
### Body
The `<body>` element provides information to send in the request. You can specify any message in the `<body>` element, or you can use the `[message]` placeholder to have FileWatcher write the change message into the body.
### Type
The `<type>` element indicates the type of request is to be sent to the endpoint. The valid values are:
| Type |
| --------- |
| JSON |
| XML|
>**Notes:** The typenames are case-sensitive, so they must be added to the configuration file exactly as shown in the table above.

The default value for the `<type>` element is `JSON`.
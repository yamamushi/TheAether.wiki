

## Event Types
 
### ReadMessage

**TypeFlags** 

| TypeFlag Field # | Description |
|-----------|-------------|
| 0 | Keyword to trigger on | 

**Data**

Formatted message to send

**Example Event Definition**:

In the following example, the trigger keyword is "hello", to which a response of "Hello @username!" will be sent: 

`{
  "TypeFlags": [
    "hello"
  ],
  "type": "ReadMessage",
  "data": "Hello _user_!"
}`
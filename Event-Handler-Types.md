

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



### TimedMessage

**TypeFlags** 

| TypeFlag Field # | Description |
|-----------|-------------|
| 0 |  Keyword to trigger on | 
| 1 |  Seconds to pause for (max 300) | 

**Data**

Formatted message to send

**Example Event Definition**:

In the following example, the event will be triggered by the keyword "hello", after which there will be a sleep period of 30 seconds. Finally, a response of "Hello @username!" will be sent: 

`{
  "TypeFlags": [
    "hello",
    "30"
  ],
  "type": "TimedMessage",
  "data": "Hello _user_!"
}`
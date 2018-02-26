# Events 

The events system is designed to be a flexible method for defining functions within discord that can be used as standalone "read and response" type functions, functions for checking the various attributes and skills of a player, functions for checking world information such as the time of day or weather, or chained together using the scripts system to create more complex interactions with NPC's or Items (though not necessarily limited to those two).

The `events` command is used for managing events (adding, removing, modifying, etc.), and must first be enabled in a room before it can be used with the following command (see the command permissions page for more information):

`~command enable events`

Table of Contents
=================

   * [Events](#events)
      * [Fields](#fields)
      * [Event Types](#event-types)
         * [Message Events](#message-events)
            * [ReadMessage](#readmessage)
            * [TimedMessage](#timedmessage)
         * [User Attribute Check Events](#user-attribute-check-events)
            * [SkillCheck](#skillcheck)
            * [HeightCheck](#heightcheck)
            * [WeightCheck](#weightcheck)
            * [AbilityCheck](#abilitycheck)
            * [ReputationCheck](#reputationcheck)
         * [User Interaction Events](#user-interaction-events)
            * [FromWallet](#fromwallet)
            * [ToWallet](#towallet)
            * [FromItem](#fromitem)
            * [ToItem](#toitem)
            * [RewardExperience](#rewardexperience)

## Fields

All Events share the following field types:

**Type**
_string_

The type name of the event.

**TypeFlags**
_string array_

As described in the following section, each type of event has varying fields that are applicable to them. 


**Attachable**
_bool_

Whether or not an event can be attached to a user or not. You would set this to true if this event is supposed to be tied to a user as part of a conversation (so that others in the room cannot trigger it). 

If set to _false_ all users will trigger event.

If set to _true_, the event will not execute if it was not registered for the user first. (See the scripting section of the documentation for further information)

**Note: **If an event is *not* attachable, all user calls to it will increment the cycle count (described below).



**LoadOnBoot**
_bool_

If set to true, the event will be loaded every time the bot starts up.

**Cycles**
_int_

Number of Runs. A setting of 0 is for infinite/indefinite runs (when you want to attach an event to an NPC, for example, as a general greeting).

**Data**
_string array_

As described in the following section, each type of event has varying data fields that are applicable to them. 



## Event Types

### Message Events

#### ReadMessage

**TypeFlags**

| TypeFlag Field # | Description |
|-----------|-------------|
| 0 | Keyword to trigger on |


**Data**

| Data Field # | Description |
|-----------|-------------|
| 0 | Formatted message to send |



**Example Event Definition**:

In the following example, the trigger keyword is "hello", to which a response of "Hello @username!" will be sent. It is configured to start at boot, and to cycle indefinitely:

`{
  "type": "ReadMessage",
  "TypeFlags": [
    "hello"
  ],
  "attachable": false,
  "loadonboot": true,
  "cycles": 0,
  "data": [
    "Hello _user_!"
  ]
}`



#### TimedMessage

**TypeFlags**

| TypeFlag Field # | Description |
|-----------|-------------|
| 0 |  Keyword to trigger on |
| 1 |  Seconds to pause for (max 300) |

**Data**

| Data Field # | Description |
|-----------|-------------|
| 0 | Formatted message to send |

**Example Event Definition**:

In the following example, the event will be triggered by the keyword "hello", after which there will be a sleep period of 30 seconds. Finally, a response of "Hello @username!" will be sent. It is configured to start at boot, and to cycle indefinitely:

`{
  "type": "TimedMessage",
  "TypeFlags": [
    "hello",
    "30"
  ],
  "attachable": false,
  "loadonboot": true,
  "cycles": 0,
  "data": [
    "Hello _user_!"
  ]
}`


### User Attribute Check Events

#### SkillCheck

#### HeightCheck

#### WeightCheck

#### AbilityCheck

#### ReputationCheck

### User Interaction Events

#### FromWallet

#### ToWallet

#### FromItem

#### ToItem

#### RewardExperience

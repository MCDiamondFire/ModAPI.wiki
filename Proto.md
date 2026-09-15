# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [clientbound/clientbound_player.proto](#clientbound_clientbound_player-proto)
    - [S2CChestReference](#-S2CChestReference)
    - [S2CPlayerSwitchMode](#-S2CPlayerSwitchMode)
  
- [clientbound/clientbound_plot.proto](#clientbound_clientbound_plot-proto)
    - [S2CCodeOperationResult](#-S2CCodeOperationResult)
    - [S2CMultiCodeOperationsResult](#-S2CMultiCodeOperationsResult)
    - [S2CPlotInfo](#-S2CPlotInfo)
    - [S2CPlotInfo.PlotPlayer](#-S2CPlotInfo-PlotPlayer)
    - [S2CPlotLineStarterUpdate](#-S2CPlotLineStarterUpdate)
    - [S2CPlotLineStarters](#-S2CPlotLineStarters)
    - [S2CPlotProfiling](#-S2CPlotProfiling)
  
    - [S2CCodeOperationResult.Error](#-S2CCodeOperationResult-Error)
    - [S2CPlotLineStarterUpdate.Action](#-S2CPlotLineStarterUpdate-Action)
  
- [clientbound/clientbound_server.proto](#clientbound_clientbound_server-proto)
    - [S2CHandshakeResponse](#-S2CHandshakeResponse)
    - [S2CHandshakeResponse.Success](#-S2CHandshakeResponse-Success)
    - [S2CPlayerInfo](#-S2CPlayerInfo)
    - [S2CServerBooster](#-S2CServerBooster)
    - [S2CServerBooster.ActiveBooster](#-S2CServerBooster-ActiveBooster)
  
    - [S2CHandshakeResponse.Error](#-S2CHandshakeResponse-Error)
  
- [common/common_code.proto](#common_common_code-proto)
    - [ChestReference](#-ChestReference)
    - [ChestReference.Argument](#-ChestReference-Argument)
    - [ChestReference.Note](#-ChestReference-Note)
    - [ChestReference.ReturnValue](#-ChestReference-ReturnValue)
    - [ChestReference.ReturnValue.Simple](#-ChestReference-ReturnValue-Simple)
    - [ChestReference.ReturnValue.Standard](#-ChestReference-ReturnValue-Standard)
  
    - [ChestReference.Value](#-ChestReference-Value)
  
- [common/common_player.proto](#common_common_player-proto)
    - [PlayerCurrency](#-PlayerCurrency)
    - [PlayerCurrency.TicketBundle](#-PlayerCurrency-TicketBundle)
    - [PlayerPermissions](#-PlayerPermissions)
  
- [common/common_plot.proto](#common_common_plot-proto)
    - [CodeLineStarter](#-CodeLineStarter)
    - [Region](#-Region)
  
    - [PlotTag](#-PlotTag)
  
- [common/common_server.proto](#common_common_server-proto)
    - [ServerInfo](#-ServerInfo)
  
    - [ServerInfo.DFServerType](#-ServerInfo-DFServerType)
  
- [common/data_type.proto](#common_data_type-proto)
    - [APILocation](#-APILocation)
    - [Template](#-Template)
  
    - [LineStarterBlock](#-LineStarterBlock)
    - [PlayerMode](#-PlayerMode)
  
- [serverbound/serverbound_player.proto](#serverbound_serverbound_player-proto)
    - [C2SPlayerMode](#-C2SPlayerMode)
    - [C2SPlayerTeleport](#-C2SPlayerTeleport)
  
- [serverbound/serverbound_plot.proto](#serverbound_serverbound_plot-proto)
    - [C2SCodeOperation](#-C2SCodeOperation)
    - [C2SMultiCodeOperations](#-C2SMultiCodeOperations)
    - [DeleteByBlockOperation](#-DeleteByBlockOperation)
    - [DeleteByLocationOperation](#-DeleteByLocationOperation)
    - [GetByBlockOperation](#-GetByBlockOperation)
    - [GetByLocationOperation](#-GetByLocationOperation)
    - [PlaceOperation](#-PlaceOperation)
    - [ReplaceByBlockOperation](#-ReplaceByBlockOperation)
    - [ReplaceByLocationOperation](#-ReplaceByLocationOperation)
  
- [serverbound/serverbound_server.proto](#serverbound_serverbound_server-proto)
    - [C2SHandshakeRequest](#-C2SHandshakeRequest)
  
- [Scalar Value Types](#scalar-value-types)



<a name="clientbound_clientbound_player-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## clientbound/clientbound_player.proto



<a name="-S2CChestReference"></a>

### S2CChestReference
Sent when the player opens a code chest.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| reference | [ChestReference](#ChestReference) |  |  |






<a name="-S2CPlayerSwitchMode"></a>

### S2CPlayerSwitchMode
Sent when the player switches modes.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [PlayerMode](#PlayerMode) |  |  |





 

 

 

 



<a name="clientbound_clientbound_plot-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## clientbound/clientbound_plot.proto



<a name="-S2CCodeOperationResult"></a>

### S2CCodeOperationResult
Sent as a response to a C2SCodeOperation message,
error is true if the operation failed (see each operation for details),
template is not empty only if a get operation succeeded.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [S2CCodeOperationResult.Error](#S2CCodeOperationResult-Error) |  |  |
| template | [string](#string) |  |  |






<a name="-S2CMultiCodeOperationsResult"></a>

### S2CMultiCodeOperationsResult
Sent as a response to a C2SMultiCodeOperations message,
contains the results of all operations requested.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| results | [S2CCodeOperationResult](#S2CCodeOperationResult) | repeated |  |






<a name="-S2CPlotInfo"></a>

### S2CPlotInfo
Sent when the player joins a plot. The plot name is a serialized Minecraft component.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [int32](#int32) |  |  |
| name | [string](#string) |  |  |
| owner_name | [string](#string) |  |  |
| owner_uuid | [string](#string) |  |  |
| plot_size | [int32](#int32) |  |  |
| build_region | [Region](#Region) |  |  |
| code_region | [Region](#Region) |  |  |
| spawn_pos | [APILocation](#APILocation) |  |  |
| is_owner | [bool](#bool) |  |  |
| is_developer | [bool](#bool) |  |  |
| is_builder | [bool](#bool) |  |  |
| tags | [PlotTag](#PlotTag) | repeated |  |
| handle | [string](#string) |  |  |
| players | [S2CPlotInfo.PlotPlayer](#S2CPlotInfo-PlotPlayer) | repeated |  |






<a name="-S2CPlotInfo-PlotPlayer"></a>

### S2CPlotInfo.PlotPlayer
Represents a player in a plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| user_name | [string](#string) |  |  |
| user_uuid | [string](#string) |  |  |
| is_owner | [bool](#bool) |  |  |
| is_developer | [bool](#bool) |  |  |
| is_builder | [bool](#bool) |  |  |
| mode | [PlayerMode](#PlayerMode) |  |  |






<a name="-S2CPlotLineStarterUpdate"></a>

### S2CPlotLineStarterUpdate
Sent when a line starter is added or removed from the plot,
requires the player to have developer permissions on the plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| line_starter | [CodeLineStarter](#CodeLineStarter) |  |  |
| action | [S2CPlotLineStarterUpdate.Action](#S2CPlotLineStarterUpdate-Action) |  |  |






<a name="-S2CPlotLineStarters"></a>

### S2CPlotLineStarters
Sent when the player joins a plot,
requires the player to have developer permissions on the plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| line_starter | [CodeLineStarter](#CodeLineStarter) | repeated |  |






<a name="-S2CPlotProfiling"></a>

### S2CPlotProfiling
Sent when the plot finishes a lag measurement,
requires the player to have developer permissions on the plot,
and be profiling the plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| cpu_usage | [int32](#int32) |  |  |





 


<a name="-S2CCodeOperationResult-Error"></a>

### S2CCodeOperationResult.Error
Represents an error that occurred while performing a code operation.

| Name | Number | Description |
| ---- | ------ | ----------- |
| NONE | 0 |  |
| NO_PERMISSION | 1 |  |
| NO_LOCATION | 2 |  |
| INVALID_LOCATION | 3 |  |
| NO_ACTION | 4 |  |
| ACTION_NOT_FOUND | 5 |  |
| NO_LOCATION_OR_TEMPLATE | 6 |  |
| INVALID_LOCATION_OR_TEMPLATE | 7 |  |
| TEMPLATE_NOT_FIT | 8 |  |
| INVALID_TEMPLATE | 10 |  |
| INTERNAL_ERROR | 9 |  |
| NO_OPERATION | 11 |  |



<a name="-S2CPlotLineStarterUpdate-Action"></a>

### S2CPlotLineStarterUpdate.Action
Represents an action performed on a line starter.

| Name | Number | Description |
| ---- | ------ | ----------- |
| ADD | 0 |  |
| CHANGE | 1 |  |
| REMOVE | 2 |  |


 

 

 



<a name="clientbound_clientbound_server-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## clientbound/clientbound_server.proto



<a name="-S2CHandshakeResponse"></a>

### S2CHandshakeResponse
Sent as a response to a C2SHandshakeRequest message.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [S2CHandshakeResponse.Error](#S2CHandshakeResponse-Error) |  |  |
| success | [S2CHandshakeResponse.Success](#S2CHandshakeResponse-Success) |  |  |






<a name="-S2CHandshakeResponse-Success"></a>

### S2CHandshakeResponse.Success
Contains connection metadata after a successful handshake.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| server_info | [ServerInfo](#ServerInfo) |  |  |






<a name="-S2CPlayerInfo"></a>

### S2CPlayerInfo
Sent after the player joins the server with their currency and permission information.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| currency | [PlayerCurrency](#PlayerCurrency) |  |  |
| permissions | [PlayerPermissions](#PlayerPermissions) |  |  |






<a name="-S2CServerBooster"></a>

### S2CServerBooster
Sent when the player joins the server.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| is_active | [bool](#bool) |  |  |
| active_booster | [S2CServerBooster.ActiveBooster](#S2CServerBooster-ActiveBooster) | optional |  |






<a name="-S2CServerBooster-ActiveBooster"></a>

### S2CServerBooster.ActiveBooster
Represents an active booster.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tipped | [bool](#bool) |  |  |
| multiplier | [int32](#int32) |  |  |
| time_remaining | [int64](#int64) |  |  |
| user_name | [string](#string) |  |  |
| user_uuid | [string](#string) |  |  |





 


<a name="-S2CHandshakeResponse-Error"></a>

### S2CHandshakeResponse.Error


| Name | Number | Description |
| ---- | ------ | ----------- |
| NONE | 0 |  |
| INVALID_PROTOCOL | 1 |  |
| INCOMPATIBLE_PROTOCOL | 2 |  |
| ALREADY_CONNECTED | 3 |  |
| NOT_APPLICABLE | 4 |  |


 

 

 



<a name="common_common_code-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/common_code.proto



<a name="-ChestReference"></a>

### ChestReference
Represents a reference to an action and its arguments,
sent when the player opens a code chest and bundled in other messages.
Display text is serialized as Minecraft components.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| material | [string](#string) |  |  |
| name | [string](#string) |  |  |
| sign_name | [string](#string) |  |  |
| description | [string](#string) | repeated |  |
| additional_info | [ChestReference.Note](#ChestReference-Note) | repeated |  |
| tags | [int32](#int32) | optional |  |
| arguments | [ChestReference.Argument](#ChestReference-Argument) | repeated |  |
| return_values | [ChestReference.ReturnValue](#ChestReference-ReturnValue) | repeated |  |
| cancellable | [bool](#bool) | optional |  |
| cancelled_automatically | [bool](#bool) | optional |  |






<a name="-ChestReference-Argument"></a>

### ChestReference.Argument
Represents an argument for the chest.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [ChestReference.Value](#ChestReference-Value) |  |  |
| plural | [bool](#bool) |  |  |
| optional | [bool](#bool) |  |  |
| description | [string](#string) | repeated |  |
| notes | [ChestReference.Note](#ChestReference-Note) | repeated |  |






<a name="-ChestReference-Note"></a>

### ChestReference.Note
Represents a note in the notes field of an action icon.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| note | [string](#string) | repeated |  |






<a name="-ChestReference-ReturnValue"></a>

### ChestReference.ReturnValue
Represents a return value of an action.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| standard_value | [ChestReference.ReturnValue.Standard](#ChestReference-ReturnValue-Standard) |  |  |
| simple_value | [ChestReference.ReturnValue.Simple](#ChestReference-ReturnValue-Simple) |  |  |






<a name="-ChestReference-ReturnValue-Simple"></a>

### ChestReference.ReturnValue.Simple
A simple return value, which only contains a text field.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| text | [string](#string) |  |  |






<a name="-ChestReference-ReturnValue-Standard"></a>

### ChestReference.ReturnValue.Standard
A standard return value, which contains the value and descriptions fields.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value_type | [ChestReference.Value](#ChestReference-Value) |  |  |
| descriptions | [string](#string) | repeated |  |





 


<a name="-ChestReference-Value"></a>

### ChestReference.Value
Represents a value type.

| Name | Number | Description |
| ---- | ------ | ----------- |
| ANY_TYPE | 0 |  |
| VARIABLE | 1 |  |
| NUMBER | 2 |  |
| TEXT | 3 |  |
| COMPONENT | 4 |  |
| LOCATION | 5 |  |
| VECTOR | 6 |  |
| LIST | 7 |  |
| DICT | 8 |  |
| POTION | 9 |  |
| PARTICLE | 10 |  |
| SOUND | 11 |  |
| SPAWN_EGG | 12 |  |
| PROJECTILE | 13 |  |
| VEHICLE | 14 |  |
| ENTITY_TYPE | 15 |  |
| BLOCK | 16 |  |
| BLOCK_TAG | 17 |  |
| ITEM | 18 |  |
| BYTE | 19 |  |
| NONE | 20 |  |


 

 

 



<a name="common_common_player-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/common_player.proto



<a name="-PlayerCurrency"></a>

### PlayerCurrency
Represents the player&#39;s currency information.
Ticket bundle names are serialized Minecraft components.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tokens | [int32](#int32) |  |  |
| tickets | [int32](#int32) |  |  |
| ticket_bundles | [PlayerCurrency.TicketBundle](#PlayerCurrency-TicketBundle) | repeated |  |
| sparks | [int32](#int32) |  |  |






<a name="-PlayerCurrency-TicketBundle"></a>

### PlayerCurrency.TicketBundle
Represents an unclaimed ticket bundle.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| event_name | [string](#string) |  |  |
| prize_name | [string](#string) |  |  |
| ticket_amount | [int32](#int32) |  |  |






<a name="-PlayerPermissions"></a>

### PlayerPermissions
Represents the player&#39;s permissions, admins will have all permissions set to their highest level.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| donor | [int32](#int32) |  |  |
| vip | [int32](#int32) |  |  |
| qa | [int32](#int32) |  |  |
| youtuber | [int32](#int32) |  |  |
| support | [int32](#int32) |  |  |
| moderation | [int32](#int32) |  |  |
| admin | [int32](#int32) |  |  |





 

 

 

 



<a name="common_common_plot-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/common_plot.proto



<a name="-CodeLineStarter"></a>

### CodeLineStarter
Represents a code line starter in the plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |
| type | [LineStarterBlock](#LineStarterBlock) |  |  |
| line_length | [int32](#int32) |  |  |
| chest | [ChestReference](#ChestReference) | optional |  |






<a name="-Region"></a>

### Region
Represents a cuboid region in the world.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| min | [APILocation](#APILocation) |  |  |
| max | [APILocation](#APILocation) |  |  |





 


<a name="-PlotTag"></a>

### PlotTag
Represents a tag, also known as a category, a plot can have.

| Name | Number | Description |
| ---- | ------ | ----------- |
| ARCADE | 0 |  |
| VERSUS | 1 |  |
| COMBAT | 2 |  |
| PARKOUR | 3 |  |
| ADVENTURE | 4 |  |
| ROLEPLAY | 5 |  |
| STRATEGY | 6 |  |
| PUZZLE | 7 |  |
| TRIVIA | 8 |  |
| RESOURCES | 9 |  |
| ELIMINATION | 10 |  |
| CREATION | 11 |  |
| MISCELLANEOUS | 12 |  |


 

 

 



<a name="common_common_server-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/common_server.proto



<a name="-ServerInfo"></a>

### ServerInfo
Represents information about the server.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| protocol_version | [string](#string) |  |  |
| bungee_name | [string](#string) |  |  |
| patch_version | [string](#string) |  |  |
| server_type | [ServerInfo.DFServerType](#ServerInfo-DFServerType) |  |  |





 


<a name="-ServerInfo-DFServerType"></a>

### ServerInfo.DFServerType
Represents a server type.

| Name | Number | Description |
| ---- | ------ | ----------- |
| MAIN | 0 |  |
| BETA | 1 |  |
| DEV | 2 |  |
| PUBLIC_TEST | 3 |  |
| PUBLIC_EVENT | 4 |  |
| LOCAL_DEV | 5 |  |
| PRIVATE | 6 |  |


 

 

 



<a name="common_data_type-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/data_type.proto



<a name="-APILocation"></a>

### APILocation
Represents a location.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| x | [double](#double) |  |  |
| y | [double](#double) |  |  |
| z | [double](#double) |  |  |
| pitch | [float](#float) |  |  |
| yaw | [float](#float) |  |  |






<a name="-Template"></a>

### Template
Represents a code template.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| json | [string](#string) |  |  |
| data | [string](#string) |  |  |





 


<a name="-LineStarterBlock"></a>

### LineStarterBlock
Represents a line starter type.

| Name | Number | Description |
| ---- | ------ | ----------- |
| EVENT | 0 |  |
| FUNCTION | 2 |  |
| PROCESS | 3 |  |



<a name="-PlayerMode"></a>

### PlayerMode
Represents a player&#39;s mode.

| Name | Number | Description |
| ---- | ------ | ----------- |
| PLAY | 0 |  |
| BUILD | 1 |  |
| DEV | 2 |  |
| CODE_STALK | 3 |  |
| VERIFY | 4 |  |
| VANISH | 5 |  |
| IDLE | 6 |  |


 

 

 



<a name="serverbound_serverbound_player-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## serverbound/serverbound_player.proto



<a name="-C2SPlayerMode"></a>

### C2SPlayerMode
Switches a player&#39;s mode,
the player must have the permission to do so.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [PlayerMode](#PlayerMode) |  |  |






<a name="-C2SPlayerTeleport"></a>

### C2SPlayerTeleport
Teleports the player to the specified location,
the player must be building or coding, and the location will be clamped to the plot boundaries.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |





 

 

 

 



<a name="serverbound_serverbound_plot-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## serverbound/serverbound_plot.proto



<a name="-C2SCodeOperation"></a>

### C2SCodeOperation
Requests to execute a code operation.
An S2CCodeOperationResult message will be sent as a response, the relevant field will be set depending on the operation requested.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| get_by_location | [GetByLocationOperation](#GetByLocationOperation) |  |  |
| get_by_block | [GetByBlockOperation](#GetByBlockOperation) |  |  |
| place | [PlaceOperation](#PlaceOperation) |  |  |
| delete_by_location | [DeleteByLocationOperation](#DeleteByLocationOperation) |  |  |
| delete_by_block | [DeleteByBlockOperation](#DeleteByBlockOperation) |  |  |
| replace_by_location | [ReplaceByLocationOperation](#ReplaceByLocationOperation) |  |  |
| replace_by_block | [ReplaceByBlockOperation](#ReplaceByBlockOperation) |  |  |






<a name="-C2SMultiCodeOperations"></a>

### C2SMultiCodeOperations
Requests to execute multiple code operations in one message.
An S2CMultiCodeOperationResult message will be sent as a response, containing the results of all operations requested.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| operations | [C2SCodeOperation](#C2SCodeOperation) | repeated |  |






<a name="-DeleteByBlockOperation"></a>

### DeleteByBlockOperation
Requests to delete the code block with the given line starter type and action name,
requires the player to have developer permissions on the plot,
and that the code block exists.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [LineStarterBlock](#LineStarterBlock) |  |  |
| action | [string](#string) |  |  |






<a name="-DeleteByLocationOperation"></a>

### DeleteByLocationOperation
Requests to delete the code block at the given location,
requires the player to have developer permissions on the plot,
and the location being a valid line starter.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |






<a name="-GetByBlockOperation"></a>

### GetByBlockOperation
Requests to get the template for the given line starter type and action name,
requires the player to have developer permissions on the plot,
and that the code block exists.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [LineStarterBlock](#LineStarterBlock) |  |  |
| action | [string](#string) |  |  |






<a name="-GetByLocationOperation"></a>

### GetByLocationOperation
Requests to get the template for the code block at the given location,
if the location is a line starter, the entire line will be returned,
otherwise only the code block will be returned,
requires the player to have developer permissions on the plot,
and the location being a valid line starter.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |






<a name="-PlaceOperation"></a>

### PlaceOperation
Requests to place a template at the given location,
requires the player to have developer permissions on the plot,
the location being a valid line starter,
and that the template will not override any blocks nor exit the plot bounds.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |
| template | [Template](#Template) |  |  |






<a name="-ReplaceByBlockOperation"></a>

### ReplaceByBlockOperation
Requests to replace the code block with the given line starter type and action name with the given template,
requires the player to have developer permissions on the plot,
and that the code block exists,
and that the template will not override any blocks nor exit the plot bounds (except for the blocks being replaced).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [LineStarterBlock](#LineStarterBlock) |  |  |
| action | [string](#string) |  |  |
| template | [Template](#Template) |  |  |






<a name="-ReplaceByLocationOperation"></a>

### ReplaceByLocationOperation
Requests to replace the code block at the given location with the given template,
requires the player to have developer permissions on the plot,
the location being a valid line starter,
and that the template will not override any blocks nor exit the plot bounds (except for the blocks being replaced).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |
| template | [Template](#Template) |  |  |





 

 

 

 



<a name="serverbound_serverbound_server-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## serverbound/serverbound_server.proto



<a name="-C2SHandshakeRequest"></a>

### C2SHandshakeRequest
Notifies the server you are interested in receiving ModAPI messages.
The client sends this during the configuration stage.
This must be sent before any ModAPI messages are sent by the client.
A S2CHandshakeResponse message will be sent in response.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| protocol_version | [string](#string) |  |  |





 

 

 

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |


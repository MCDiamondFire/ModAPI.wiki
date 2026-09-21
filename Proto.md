# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [clientbound/clientbound_player.proto](#clientbound_clientbound_player-proto)
    - [S2CActionReference](#-S2CActionReference)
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
    - [ApiActionReference](#-ApiActionReference)
    - [ApiActionReference.Argument](#-ApiActionReference-Argument)
    - [ApiActionReference.Note](#-ApiActionReference-Note)
    - [ApiActionReference.ReturnValue](#-ApiActionReference-ReturnValue)
    - [ApiActionReference.ReturnValue.Simple](#-ApiActionReference-ReturnValue-Simple)
    - [ApiActionReference.ReturnValue.Standard](#-ApiActionReference-ReturnValue-Standard)
    - [ApiCodeTemplate](#-ApiCodeTemplate)
  
    - [ApiActionReference.Value](#-ApiActionReference-Value)
    - [ApiLineStarterType](#-ApiLineStarterType)
  
- [common/common_player.proto](#common_common_player-proto)
    - [ApiCurrencies](#-ApiCurrencies)
    - [ApiCurrencies.TicketBundle](#-ApiCurrencies-TicketBundle)
    - [ApiRanks](#-ApiRanks)
  
    - [ApiMode](#-ApiMode)
    - [ApiRanks.Rank](#-ApiRanks-Rank)
  
- [common/common_plot.proto](#common_common_plot-proto)
    - [ApiLineStarter](#-ApiLineStarter)
  
    - [ApiPlotTag](#-ApiPlotTag)
  
- [common/common_server.proto](#common_common_server-proto)
    - [ServerInfo](#-ServerInfo)
  
    - [ServerInfo.DFServerType](#-ServerInfo-DFServerType)
  
- [common/data_type.proto](#common_data_type-proto)
    - [APILocation](#-APILocation)
    - [ApiRegion](#-ApiRegion)
  
- [frame.proto](#frame-proto)
    - [ClientboundEvent](#-ClientboundEvent)
    - [ClientboundFrame](#-ClientboundFrame)
    - [ClientboundResponse](#-ClientboundResponse)
    - [S2CProtocolError](#-S2CProtocolError)
    - [ServerboundCommand](#-ServerboundCommand)
    - [ServerboundFrame](#-ServerboundFrame)
    - [ServerboundRequest](#-ServerboundRequest)
  
    - [S2CProtocolError.Code](#-S2CProtocolError-Code)
  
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



<a name="-S2CActionReference"></a>

### S2CActionReference
Sent when the player opens a code chest.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| reference | [ApiActionReference](#ApiActionReference) |  |  |






<a name="-S2CPlayerSwitchMode"></a>

### S2CPlayerSwitchMode
Sent when the player switches modes.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [ApiMode](#ApiMode) |  |  |





 

 

 

 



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
| build_region | [ApiRegion](#ApiRegion) |  |  |
| code_region | [ApiRegion](#ApiRegion) |  |  |
| spawn_pos | [APILocation](#APILocation) |  |  |
| is_owner | [bool](#bool) |  |  |
| is_developer | [bool](#bool) |  |  |
| is_builder | [bool](#bool) |  |  |
| tags | [ApiPlotTag](#ApiPlotTag) | repeated |  |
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
| mode | [ApiMode](#ApiMode) |  |  |






<a name="-S2CPlotLineStarterUpdate"></a>

### S2CPlotLineStarterUpdate
Sent when a line starter is added or removed from the plot,
requires the player to have developer permissions on the plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| line_starter | [ApiLineStarter](#ApiLineStarter) |  |  |
| action | [S2CPlotLineStarterUpdate.Action](#S2CPlotLineStarterUpdate-Action) |  |  |






<a name="-S2CPlotLineStarters"></a>

### S2CPlotLineStarters
Sent when the player joins a plot,
requires the player to have developer permissions on the plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| line_starter | [ApiLineStarter](#ApiLineStarter) | repeated |  |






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
Sent after the player joins the server with their currency and rank information.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| currency | [ApiCurrencies](#ApiCurrencies) |  |  |
| ranks | [ApiRanks](#ApiRanks) |  |  |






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



<a name="-ApiActionReference"></a>

### ApiActionReference
Represents a reference to an action and its arguments,
sent when the player opens a code chest and bundled in other messages.
Display text is serialized as Minecraft components.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| material | [string](#string) |  |  |
| name | [string](#string) |  |  |
| sign_name | [string](#string) |  |  |
| description | [string](#string) | repeated |  |
| additional_info | [ApiActionReference.Note](#ApiActionReference-Note) | repeated |  |
| tags | [int32](#int32) | optional |  |
| arguments | [ApiActionReference.Argument](#ApiActionReference-Argument) | repeated |  |
| return_values | [ApiActionReference.ReturnValue](#ApiActionReference-ReturnValue) | repeated |  |
| cancellable | [bool](#bool) | optional |  |
| cancelled_automatically | [bool](#bool) | optional |  |






<a name="-ApiActionReference-Argument"></a>

### ApiActionReference.Argument
Represents an argument for the chest.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [ApiActionReference.Value](#ApiActionReference-Value) |  |  |
| plural | [bool](#bool) |  |  |
| optional | [bool](#bool) |  |  |
| description | [string](#string) | repeated |  |
| notes | [ApiActionReference.Note](#ApiActionReference-Note) | repeated |  |






<a name="-ApiActionReference-Note"></a>

### ApiActionReference.Note
Represents a note in the notes field of an action icon.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| note | [string](#string) | repeated |  |






<a name="-ApiActionReference-ReturnValue"></a>

### ApiActionReference.ReturnValue
Represents a return value of an action.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| standard_value | [ApiActionReference.ReturnValue.Standard](#ApiActionReference-ReturnValue-Standard) |  |  |
| simple_value | [ApiActionReference.ReturnValue.Simple](#ApiActionReference-ReturnValue-Simple) |  |  |






<a name="-ApiActionReference-ReturnValue-Simple"></a>

### ApiActionReference.ReturnValue.Simple
A simple return value, which only contains a text field.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| text | [string](#string) |  |  |






<a name="-ApiActionReference-ReturnValue-Standard"></a>

### ApiActionReference.ReturnValue.Standard
A standard return value, which contains the value and descriptions fields.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value_type | [ApiActionReference.Value](#ApiActionReference-Value) |  |  |
| descriptions | [string](#string) | repeated |  |






<a name="-ApiCodeTemplate"></a>

### ApiCodeTemplate
Represents a code template.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| data | [string](#string) |  |  |





 


<a name="-ApiActionReference-Value"></a>

### ApiActionReference.Value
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



<a name="-ApiLineStarterType"></a>

### ApiLineStarterType
Represents a line starter type.

| Name | Number | Description |
| ---- | ------ | ----------- |
| EVENT | 0 |  |
| FUNCTION | 1 |  |
| PROCESS | 2 |  |


 

 

 



<a name="common_common_player-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/common_player.proto



<a name="-ApiCurrencies"></a>

### ApiCurrencies
Represents the player&#39;s currency information.
Ticket bundle names are serialized Minecraft components.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tokens | [int32](#int32) |  |  |
| tickets | [int32](#int32) |  |  |
| ticket_bundles | [ApiCurrencies.TicketBundle](#ApiCurrencies-TicketBundle) | repeated |  |
| sparks | [int32](#int32) |  |  |






<a name="-ApiCurrencies-TicketBundle"></a>

### ApiCurrencies.TicketBundle
Represents an unclaimed ticket bundle.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| event_name | [string](#string) |  |  |
| prize_name | [string](#string) |  |  |
| ticket_amount | [int32](#int32) |  |  |






<a name="-ApiRanks"></a>

### ApiRanks
Represents the player&#39;s ranks.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ranks | [ApiRanks.Rank](#ApiRanks-Rank) | repeated |  |





 


<a name="-ApiMode"></a>

### ApiMode
Represents a player&#39;s mode.

| Name | Number | Description |
| ---- | ------ | ----------- |
| PLAY | 0 |  |
| BUILD | 1 |  |
| DEV | 2 |  |
| CODE_SPECTATE | 3 |  |
| VERIFY | 4 |  |
| VANISH | 5 |  |
| SPAWN | 6 |  |
| UNKNOWN | 7 |  |



<a name="-ApiRanks-Rank"></a>

### ApiRanks.Rank


| Name | Number | Description |
| ---- | ------ | ----------- |
| NOBLE | 0 |  |
| EMPEROR | 1 |  |
| MYTHIC | 2 |  |
| OVERLORD | 3 |  |
| VIP | 4 |  |
| TESTER | 5 |  |
| YOUTUBER | 6 |  |
| JR_HELPER | 7 |  |
| HELPER | 8 |  |
| SR_HELPER | 9 |  |
| JR_MOD | 10 |  |
| MOD | 11 |  |
| SR_MOD | 12 |  |
| DEV | 13 |  |
| ADMIN | 14 |  |
| OWNER | 15 |  |


 

 

 



<a name="common_common_plot-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common/common_plot.proto



<a name="-ApiLineStarter"></a>

### ApiLineStarter
Represents a code line starter in the plot.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |
| type | [ApiLineStarterType](#ApiLineStarterType) |  |  |
| line_length | [int32](#int32) |  |  |
| chest | [ApiActionReference](#ApiActionReference) | optional |  |





 


<a name="-ApiPlotTag"></a>

### ApiPlotTag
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
| EVENT | 4 |  |
| LOCAL | 5 |  |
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






<a name="-ApiRegion"></a>

### ApiRegion
Represents a cuboid region in the world.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| min | [APILocation](#APILocation) |  |  |
| max | [APILocation](#APILocation) |  |  |





 

 

 

 



<a name="frame-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## frame.proto



<a name="-ClientboundEvent"></a>

### ClientboundEvent



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| player_info | [S2CPlayerInfo](#S2CPlayerInfo) |  |  |
| server_booster | [S2CServerBooster](#S2CServerBooster) |  |  |
| plot_info | [S2CPlotInfo](#S2CPlotInfo) |  |  |
| plot_line_starters | [S2CPlotLineStarters](#S2CPlotLineStarters) |  |  |
| plot_line_starter_update | [S2CPlotLineStarterUpdate](#S2CPlotLineStarterUpdate) |  |  |
| plot_profiling | [S2CPlotProfiling](#S2CPlotProfiling) |  |  |
| player_switch_mode | [S2CPlayerSwitchMode](#S2CPlayerSwitchMode) |  |  |
| action_reference | [S2CActionReference](#S2CActionReference) |  |  |






<a name="-ClientboundFrame"></a>

### ClientboundFrame



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| response | [ClientboundResponse](#ClientboundResponse) |  |  |
| event | [ClientboundEvent](#ClientboundEvent) |  |  |






<a name="-ClientboundResponse"></a>

### ClientboundResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| request_id | [uint64](#uint64) |  |  |
| handshake_response | [S2CHandshakeResponse](#S2CHandshakeResponse) |  |  |
| code_operation_result | [S2CCodeOperationResult](#S2CCodeOperationResult) |  |  |
| multi_code_operations_result | [S2CMultiCodeOperationsResult](#S2CMultiCodeOperationsResult) |  |  |
| protocol_error | [S2CProtocolError](#S2CProtocolError) |  |  |






<a name="-S2CProtocolError"></a>

### S2CProtocolError



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| code | [S2CProtocolError.Code](#S2CProtocolError-Code) |  |  |






<a name="-ServerboundCommand"></a>

### ServerboundCommand



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| player_teleport | [C2SPlayerTeleport](#C2SPlayerTeleport) |  |  |
| player_mode | [C2SPlayerMode](#C2SPlayerMode) |  |  |






<a name="-ServerboundFrame"></a>

### ServerboundFrame



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| request | [ServerboundRequest](#ServerboundRequest) |  |  |
| command | [ServerboundCommand](#ServerboundCommand) |  |  |






<a name="-ServerboundRequest"></a>

### ServerboundRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| request_id | [uint64](#uint64) |  |  |
| handshake_request | [C2SHandshakeRequest](#C2SHandshakeRequest) |  |  |
| code_operation | [C2SCodeOperation](#C2SCodeOperation) |  |  |
| multi_code_operations | [C2SMultiCodeOperations](#C2SMultiCodeOperations) |  |  |





 


<a name="-S2CProtocolError-Code"></a>

### S2CProtocolError.Code


| Name | Number | Description |
| ---- | ------ | ----------- |
| UNKNOWN | 0 |  |
| UNSUPPORTED_REQUEST | 1 |  |
| INVALID_REQUEST | 2 |  |


 

 

 



<a name="serverbound_serverbound_player-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## serverbound/serverbound_player.proto



<a name="-C2SPlayerMode"></a>

### C2SPlayerMode
Switches a player&#39;s mode,
the player must have the permission to do so.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [ApiMode](#ApiMode) |  |  |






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
| type | [ApiLineStarterType](#ApiLineStarterType) |  |  |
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
| type | [ApiLineStarterType](#ApiLineStarterType) |  |  |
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
| template | [ApiCodeTemplate](#ApiCodeTemplate) |  |  |






<a name="-ReplaceByBlockOperation"></a>

### ReplaceByBlockOperation
Requests to replace the code block with the given line starter type and action name with the given template,
requires the player to have developer permissions on the plot,
and that the code block exists,
and that the template will not override any blocks nor exit the plot bounds (except for the blocks being replaced).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [ApiLineStarterType](#ApiLineStarterType) |  |  |
| action | [string](#string) |  |  |
| template | [ApiCodeTemplate](#ApiCodeTemplate) |  |  |






<a name="-ReplaceByLocationOperation"></a>

### ReplaceByLocationOperation
Requests to replace the code block at the given location with the given template,
requires the player to have developer permissions on the plot,
the location being a valid line starter,
and that the template will not override any blocks nor exit the plot bounds (except for the blocks being replaced).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [APILocation](#APILocation) |  |  |
| template | [ApiCodeTemplate](#ApiCodeTemplate) |  |  |





 

 

 

 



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


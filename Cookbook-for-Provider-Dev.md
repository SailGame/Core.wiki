# Overview

There are 3 components in our system: client, core, provider.

## core
Core is a server, both client and provider connect to core.
Core has below functionalities:
- Account Management
  - client must send register and login to core to retrive a token
- Room Management
  - All of room requests require a token.
  - Client could create/set/list/query/join/exit/ a room.
    - Right now, we use 'set' instead of 'create' to specify the Game and any Game Setting. So, you could play different games in the same room.
  - When client is already in a room, it could declare it's ready.
- Game Management
  - After each client in a room is ready, core starts the game automatically.
    - core just sends a 'StartGame' to provider, this msg contains GameName, Custom Game Setting from 'set room'.

## provider
In a word, a provider supports a specific game.
- When the provider starts, it builds bi-directional connection with core and sends a 'RegisterMsg' instantly to declare which game it supports.
- Until a room with several clients is ready, core sends 'StartGame' to provider.
  - The 'StartGame' contains a list of userID, in following game interation, we use the userID to specify the user.
  - Besides, there is a custom field (grpc.Any) in 'StartGame', it's defined by Provider Dev.
    - The 'any field' in 'StartGame' is GameSetting. It's designed for optioanl game parameters. e.g. Texas: small blind count. roundTime. Uno: canDoubtDraw4.
  - Provider is responsible for broadcasting 'StartGame' to clients.
    - This should be implemented by 'NotifyMsg', provider sends 'NotifyMsg' to core, and core helps forward it to clients.
    - NotifyMsg also has a custom field, which could be used for custom 'StartGame'. e.g. Texas and uno should send different cards.

## client
Client must be aware of both 'core protocol' and 'custom game msg'.
- It fills the 'custom field in core proto' with 'custom game msg'. (OperationInRoom)
- there is no bi-directional connection between client and core. The request from client to core is stateless, client has to pass token in every msg. Besides, client must 'listen' to core (ListenMsg), this is a one-way stream. Core sends room change, msg from provider and chat msg through this stream.
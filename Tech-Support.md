# Overview
The Tech Support chat feature leverages .ASP.NET's SignalR to enable real time communication between a client and our tech support staff. SignalR utilizes web-sockets to make this happen.

## Models
1. MessageDTO
- chatroomId (string)
- user (string)
- message (string)
- Date (DateTime)

2. TicketDTO
- chatRoomId (string)
- user (string)
- message (string)
- open (bool)

## Server 
The entirety of the server-side functionality occurs within the ChatHub, which extends SignalR's built-in Hub. The name of each method within ChatHub corresponds to the route that the frontend must call to when sending a message, and the return value of each hub method must also link to the listeners within the frontend. 

### Methods
1. JoinSupportChat
- Parameters: none.
- Returns: Task && messages all members of 'techSupport' group.

2. TechSupportJoinsConversation
- Parameters: privateRoomKey (string).
- Returns: Task && messages all members of the private room an announcement in addition to the privateRoomKey.

3. OpenTicket
- Parameters: privateRoomKey (string), initialMessage (MessageDTO)
- Returns: Task && messages all support staff of an open ticket along with its ticketId

4. SendChat
- Parameters: newMessage (MessageDTO), privateRoomKey (string)
- Returns: Task && newMessage to all members of privateChatRoom

5. CloseTicket
- Parameters: ChatRoomId (string), finalMessage (MessageDTO)
- Returns: Task && finalMessage to all members of privateChatRoom

## Client
The purpose of the client side logic is simply to send messages to the hub & receive its response only. Messages are sent via a signalR.HubConnection.invoke method, with the first parameter taking the desired server Hub method name alongside the necessary parameters. Hub responses are listened for via signalR.HubConnection.on method, with the first parameter being the desired Hub response channel alongside any other relevant return values.
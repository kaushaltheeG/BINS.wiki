## API Endpoints 

### users
* GET /api/users/:id - retrieves user data after login
* POST /api/users - sign up
* PATCH /api/users/:id - update an existing user
* DELETE /api/users/:id - delete an existing user

## session
* POST /api/session - log in
* DELETE /api/session - log out

## workarea 
* GET /api/workareas-search - retrieve all workareas for a user search and join 
* GET /api/workareas - after login, should be able to retrieve all of the current user's workareas via membership 
* POST /api/workareas - creates workarea using strong params 
* GET /api/workareas/:id - retrieve all the channels, direct messages, group chats, messages, etc associated with the selected workarea 
* PATCH /api/workareas/:id - updates workarea such as image URL, owner, and name; only the owner 
* DELETE /api/workareas/:id - deletes workarea and all its associated data; only the owner
* POST /api/workareas/:id/membership - create a membership to that workarea 
* DELETE /api/workareas/:id/membership - delete membership to that workarea 

## pods 
* GET /api/pods/:id - retrieves all the previous messages to this specific pod within its belonged to workarea 
* POST /api/pods - create a pod within its workarea using strong params 
* PATCH /api/pods/:id - update the pod, only admin 
* DELETE /api/pods/:id - delete the pod; only admin 
* POST /api/pods/:id/membership - create a membership to that pod 
* DELETE /api/pods/:id/membership - delete membership to that pod

## direct messages 
* GET /api/direct-messages/:id - retrieves all past messages between two user within a certain workarea 
* POST /api/direct-messages - able to create a direct message with someone 
* DELETE /api/direct-messages/:id - close direct messaging, when a user exits 

## group chat 
* GET /api/group-chats/id - retrieves all past messages within the chat 
* POST /api/group-chats - able to create a group chat 
* DELETE /api/group-chats/:id - close group chat, when a user exits 

# messages 
* POST /api/messages - create a message 
* PATCH /api/messages/:id - update/'edit' the message 
* DELETE /api/messages/:id - delete a message 

# threads 
* POST /api/threads - start a new thread 
* PATCH /api/threads/:id - update/'edit' the thread





# Feature List 

### 1. Deploying (0.5 days) (1/13/23)
* Platform: TBD

### 2. Authentication and Main Page (3 days)(12/23/22 to 12/26/22)
* Set up the Backend database schema and required validations
* User is able to create an account, sign in and sign out 
* Frontend sign up & sign in page 
* Frontend Auth
  * user cannot access the app's features without being signed in
  * If not logged in, the user is redirected to the sign-up/sign-in page
* Demo Login 
  * Allow the user to demo the app with preset work areas and channels
     * Demo abilities will be implemented alongside the non-demo feature

### 3. Work Area and Live Chat (4 days) (12/26/23 to 12/29/23)
* Once logged in, the user is taken to their main screen
* User able to add and toggle between work areas
* Able to see other users' within the work area
* User is able to see, retrieve, and send messages in real-time via WebSockets 
* Chatting ability will be functional on one page till channels are implemented 

### 4. Channels (3 days) (12/30/22 to 1/2/23)
* User is able to see the specified channels within a specific work area 
* Live chat will be refactored so that messages render to the specified channel
* Users are able to create channels, add other users, make the channel public or private, and delete the channel within a work area
* Users are able to join and leave a channel
   * If the channel is private, a user can request to be added 

### 5. Direct Message (2 days) (1/2/23 to 1/4/23)
* Utilize the live-chat ability to allow the user to message a specified user 
* Messages between users are stored in the database
* User will be able to create, read, edit and delete messages

### 6. Group Chat (1/5/23 day)
* Utilize live chat and direct message ability to allow the user to send a message to multiple people
* The multi-people direct message will appear under the direct messages section  
* Members of the group can be added or removed 

### 7. Production README (0.5 days) (1/13/23)

## Bonus 
* Notifications
  * some CSS indicator over the channel or direct message if the user has not read the message
* Theme toggling 
  * between light and dark
* Direct message Thread
* Search Functionality 
  * allow the user to search through past messages 
* Emojis/Reactions 
  * Add basic emojis to allow users to react to a message 
* Profile Customization
  * Allow users to personalize and input info into their profile  


 

# Feature List 

### 1. Deploying (0.5 days) (1/13/23)
* Platform: Render

### 2. Authentication and Main Page (3 days)(12/23/22 to 12/26/22)
* Set up the Backend database schema and required validations
* User is able to create an account, sign in and sign out 
* Frontend sign up & sign in page 
* Frontend Auth
  * user cannot access the app's features without being signed in
  * If not logged in, the user is redirected to the sign-up/sign-in page
* Demo Login 
  * Allow the user to demo the app with preset work areas and pods.
     * Demo abilities will be implemented alongside the non-demo feature

### 3. Work Area and Live Chat (4 days) (12/26/23 to 12/29/23) ~ CRU
* Once logged in, the user is taken to their main screen
* Able to **create** new work areas 
   * Able to **create** and **toggle** 
* Able to **leave** the current work area
* Able to **toggle** between work areas 
* Users can **join** work area they are not subscribed to
* Users & newly created users can **join** a work area and be automatically added to all public pods 
* User is able to see, retrieve, and send messages in real-time via WebSockets 
* Chatting ability will be functional on one page till pods are implemented 

### 4. Pods(channels) (3 days) (12/30/22 to 1/2/23) ~ CRUD
* User is able to **see** the specified pod within a specific work area 
* Live chat will be refactored so that messages render to the specified pod
* Users are able to **create**, **add** other users, make public or private, **delete** (admin only), and **edit** pods within a work area.
* Users are able to **destroy** their membership from a pods

### 5. Direct Message & Group Chat (2 days) (1/2/23 to 1/4/23) ~ CRUD
* Utilize the live-chat ability to allow the user to message a specified user or multiple people
* Messages between users are stored in the database
* Able to **leave** or **add** work area members to a group chat
* User will be able to **create** a direct message/group chat with or without a message prefilled
   * Will be able to **find** preexisting direct message/group chat


### 6. Messages (1/5/23 day) ~ CRUD
* Be able to **see** messages within a pod or direct message via WebSockets effectively 
* Able to **create**, **edit**, and **delete** a message 


### 7. Production README (0.5 days) (1/13/23)

## Bonus 
* Notifications
  * some CSS indicator over the pod or direct message if the user has not read the message
* Theme toggling 
  * between light and dark
* Direct message Thread
* Search Functionality 
  * allow the user to search through past messages 
* Emojis/Reactions 
  * Add basic emojis to allow users to react to a message 
* Profile Customization
  * Allow users to personalize and input info into their profile  


 

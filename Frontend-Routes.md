# Frontend Routes with its Corresponding Components 

* / 
  * Splash page:  when a user enters sight and not signed 
  * will have NavBar with SignUp and SignIn 
* /login 
  * SessionForm
* /signup
  * SessionForm 
* /client_{name}
  * Profile component to the top right 
    * logout 
  * All workareas the user is a member of 
  * Create a new workarea 
  * Shows all existing workspaces user could join 
* /client_{name}/{workarea_name}/{pod_name}
  * Profile component to the top right 
    * logout 
  * Search bar for pods or other users 
  * As soon as a workarea is selected, the WorkArea component and the first pod is displayed with Message component 
  * NavBar to the left displaying all the pods, direct messages, and group chat the user is a member of 
    * As the user toggles among their different chats, the path will dynamically change but the same components will render 
       * /client_{name}/{workarea_name}/{pod/dm/gc_name}
    * All pods, direct messages, and group chats will share the Workarea and Message components 

## NavBar when user is within a workarea 
*  Display all user memberships Display all user memberships 
* Workarea 
  * clicking the workarea name 
     * able to toggle among different workareas 
     * Go back to /client_{name} path 
  * create a new message button 
     * send a message to an existing pods, direct message, or group chat 
     * user is able to do a "to: search" and send a message 
        * when finished doing a "to: search", will re-render that chat's component 
        * the typed out message will persist through re-renders of the "to: search"
  
* Pod List 
  * Shows all pods user is part of within workarea 
  * Create a new pod to the workarea 
     * have the Create-Pod modal/pop-up 
* Direct Messages/Group Chat lis 
  * Show all direct messages and group chats 
  * Create a new direct message 
     * have the Create-DM/GC modal/pop-up 

* Side Note: Create-Pod and Create-DM/GC will be the same component 

  
    
 

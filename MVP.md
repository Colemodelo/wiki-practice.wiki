Front End *wip*  
Backend *wip*  

## User Stories  
Each of these should define an __end-to-end flow__ of what a user can do in the app (like a branch of functionality).  

1. Admin Flow @route /admin  
   Admin can add tasks to specific weeks via admin panel. Links for all homework. No authorization.
    A. Log in for admin  
    B. Admin has an admin panel that allows  
        i. Adding tasks for specific weeks  
        ii. Ability to draft weeks for later manual publishing  
        iii. Published view and unpublished view  

2. User flow - @route /  
    A. Main page opens to Getting started page (static) that shows:  
        i. Intro information  
        ii. Intro to Leon videos  
        iii. Nudge for users to join Discord if they haven't already  
        iv. Buttons: "Start at first week", and "Jump to latest week"  
    B. Main page  
        i. Includes "If you're new we recommend: Getting started page" at the top  
    C. Sidebar for all current weeks  
    D. Nav to navigate to previous weeks  
    E. Users can check completed tasks using localStorage  
        i. On refresh session, jumping to where they left - cookie?  
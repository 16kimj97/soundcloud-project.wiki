# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
    * I would like to be able to enter my email, username, preferred password, first name, last name, city, country, and bio, on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and authorized user, I want to be able to log in for the website via the log-in form. 
    * When I'm on the /login page:
    * I would like to be able to enter email/username, passsword on a clearly laid out form. 
    * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

## Log Out
* As a logged in user, I want to be able to log out. 
    * When I click the logout button:
    * I would like the website to log me out successfully and redirect to the main/home page.  
    * I would like the log-out button to only show when user is successfully logged in
 
## View User Profile 
* As a logged in user, I want to be able to view my user profile. 
    * When I click the profile button:
    * I would like the website to reroute to the user profile page.  
    * I would like the profile button to only show when user is succesfully logged in. 
    * When on the user profile page I would like to see a list of songs and playlists that user has created

#Songs 

## View all songs  
* As a user, I want to be able to view a list of all songs. 
    * When I click the home button:
    * I would like the website to reroute the home page that contains a list of all songs.  
    * I should be able to scroll through the list of songs to the right to view more songs
    * When I click the song tile i would like for it to reroute me to the songs detail page. 
            * Where the song information is displayed
            * Likes and comments are displayed
            * Song is playable on press on icon button 

##Upload a song
* As a logged in user, I want to be able to upload a music file. 
    * When I click the upload button:
    * I would like the website to reroute me to a upload form.  
            * Where I can set privacy to public or private
            * after I upload file I would like to be rerouted to a basic info form:
                  * Where I can fill out Title, Genre, Tags, and Description
                  * Where I can upload an image file to display on song tile
##Update a song 
* As a logged in user that matches song owner id:
    * When I click the update button on song detail page:
    * I would like the website to reroute me to a update form.  
            * Where I can update Title, Genre, Tags, and Description
            * Where I can update image file to display on song tile

##Delete a song 
* As a logged in user that matches song owner id:
    * When I click the delete button on song detail page:
    * I would like the website to delete the song file as well as all the song info.  

#Playlists

##View all playlists 
* As a user I would like to able to view all playlists on main/landing page:
    * I should be able to scroll the list of playlists to the right to view more playlists 

##View Users Playlists
* As a logged in user that matches playlist owner id I would like to be able click a button on the user profile page that opens a playlist list:
    * Clicking playlist tile should take user to playlist detail page

##Create a playlist 
* As a logged in user I would like to be able to create a playlist by clicking a create playlist button on song detail page:
    * create a playlist button should open a form that allows user to create a title for playlist 
            * form will have a private or public setting 
            * form will display a list of all songs being added to playlist
    * When submit button is created it displays songId image as playlist tile image

##Add song to playlist 
* As a logged in user that matches playlist owner id would like to be able to add song to playlist by clicking a add to playlist button on song detail page:
    * add song to playlist button will open up a form:
            * form will display list of all users playlists
            * form will display song count in each playlist 
            * form will have a Add to playlist button next to each playlist 
            * add to playlist button will change to added after being clicked.  

##remove song from playlist 
* As a logged in user that matches playlist owner id would like to be able to delete playlist track by clicking on the edit playlist button on user profile page:
    * edit playlist button will open up a form containing playlist info and tracklist:
            * form will display list of all tracks
            * form will have a delete button next to each track that deletes the song from playlist
            * form will only delete song after submit change button is clicked 

##remove playlist 
* As a logged in user that matches playlist owner id would like to be able to delete playlist by clicking on the delete playlist button on user profile page:
    * delete playlist button will open up a form asking confirmation on delete:
            * form will display two buttons, confirm, or not confirm

## View Likes
* As a user I would like to be able to see all likes on the song detail page:
    * likes will have a heart icon before the likes count 

## Add Like 
* As a logged in user I would like to be able to click the like button on the song detail page:
    * use may only like single song once
    * clicking like button will increase the like count displayed 
    * clicking like button will change button to liked.  

  
 ## Delete Like 
* As a logged in user I would like to be able to click the liked button on the song detail page:
    * user may only click liked once
    * clicking liked will change button back to like 
    * clicking the liked button will decrease the like count displayed 

#Comments 

##View Comments 
* As a user I would like to be able to see comments on the song detail page:
    * comments section will contain comment, created_at, username 
    * each comment will have a like count next to it with a heart icon 
    * below each comment will have a reply button to create reply 

##Add a Comment
* As a logged in user i would like to be able to create a comment on the song detail page:
    * add comment section will be right above the like section 
    * comment section will be a text box with the "write a comment"
    * submit comment button will be an arrow '
            * submitting comment will display comment at top of list on comment section 

##Update a Comment
* As a logged in user that matches comment owner id i would like to be able to update a comment on the song detail page:
    * comment will have update button next to it 
    * clicking comment button will open up a form, with comment info
            * comment text box will already display previously written comment 
            * submitting comment change comment 
 
 
 ##Delete a Comment
* As a logged in user that matches comment owner id i would like to be able to deletea comment on the song detail page:
    * comment will have delete button next to it 
    * clicking delete button will open up a popup, with confirmation, cancel doesn't delete, yes will delete 
 










 
 
















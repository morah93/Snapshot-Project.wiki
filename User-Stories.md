User Stories

Users

Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.
Log in

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the lob-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.
Demo User

As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.
Log Out

As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
I can log out of my account and be redirected to a page displaying recent FauxTweets.
So that I can easily log out to keep my information secure.
Photos

Upload Photos

As a logged-in user, I want to be able to upload a selection of photos to my page
When I'm on the /photos/upload page:
I can upload a photo(s) from my hard drive to add to my profile.
So I can display my images from the sporting events that I attended for others to see and enjoy or feel inspired by.
View Photos

As a logged-in or logged-out user, I want to be able to view photos posted about sports by everyone on the site
When I'm on the /photos page:
I can view the sports photos taken and uploaded by users
So I can see and interact with the amazing shots taken by others during sporting events
Edit Photo Details

As a logged-in, I want to be able to edit the details of my photos posted about sports in case I have made a typo or posted misinformation about the event the photo is from.
When I'm on the /photos/:photoid/edit-details page:
I can click "Edit" to make permanent changes to Photo Details that I have posted
So that I can fix any errors I made when uploading the photo
Deleting Photos

As a logged-in user, I want to be able to delete one of my photos by clicking a Delete button associated with the Photo anywhere that Photo appears.
When I'm on the /photos /photos/:photoid /users/:userid/photos pages:
I can click "Delete" to permanently delete Photos I have posted.
So that when I realize I shouldn't have publicly posted a photo, I can easily remove it.
Albums

Create an Album

As a logged-in user, I want to be able to group a selection of photos on my page into an album
When I'm on the /albums/new page:
I can create an album of photos I have uploaded to my page and group them together. Photos can be added to more than one album of the users choosing
So I can display my images from specific sporting adventures in a group for others to see all the photos I took at certain events.
View Albums

As a logged-in or logged-out user, I want to be able to view albums made from sporting events by everyone on the site
When I'm on the /users/:userid/albums page:
I can view the sporting event albums made by users
So I can see and interact with the amazing collection of shots taken by others during sporting events
Edit Albums

As a logged-in, I want to be able to edit the details and photos posted in my albums in case I have made a typo or added a photo from a different event in the wrong album.
When I'm on the /albums/:albumid/edit-details page:
I can click "Edit" to make permanent changes to Album Details and Photos that I have posted
So that I can fix any errors I made when creating the album
Deleting Albums

As a logged-in user, I want to be able to delete one of my Albums by clicking a Delete button associated with the Album anywhere that Album appears.
When I'm on the /users/:userid/albums pages:
I can click "Delete" to permanently delete an Album I have created, but not the photos in them.
So that when I realize I shouldn't have created an Album for an event I can easily remove it.
Tags

Create Tags

As a logged-in user, I want to be able to add tags to my images when uploading them as well as after uploading.
When I'm on the '/photos/upload', and '/photos/:photoId/edit' forms:
I can click on the "Tags" input field and add tags in the format of (Example,Tag,Format)
So when I view the image details it will have the associated tags connected to it and clickable
View Tags

As a logged-in or logged-out user, I want to be able to view the tags on an image and see related images with the same tag.
When I'm on the '/photos/:photoId' pages:
I can click on a tag that is on the image and be redirected to a page with all images with the same tag
So when I want to see other related images to the same tag, they're easy to access at my disposal.
Update Tags

As a logged-in user, I want to be able to edit tags on my images after they have been uploaded.
When I'm on the '/photos/:photoId/edit' form:
I can click on the "Tags" input field and edit the tags currently input and adjust them to my new liking in the format of (Example,Tag,Format)
So when I view the image details it will have the corrected associated tags connected to it and clickable
Delete Tags

As a logged-in user, I want to be able to remove tags from my images after uploading them.
When I'm on the '/photos/:photoId/edit' form:
I can click on the "Tags" input field and delete tags I no longer want to be associated with my image
So when I view the image details it will no longer have the tags I don't desire to be there attached to it as well as have the associated tags connected to it and clickable
Comments

Create Comments

As a logged-in user, I want to be able to add comments to an image when viewing it.
When I'm on the '/photos/:photoId' pages:
I can click on the "Comments" Textarea and submit a comment on the image I am viewing
So when I see an image I want to leave my opinion on I can.
Read Comments

As a logged-in or logged-out user, I want to be able to see comments left on the image I am currently viewing.
When I'm on the '/photos/:photoId' pages:
I can see all the comments created for the image I am seeing
So when I can see other opinions as well as mine if I have left any
Update Comments

As a logged-in user, I want to be able to edit a comment I have left
When I'm on the '/photos/:photoId' pages:
I can edit any of the comments I have created on the image I am seeing
So in the scenario I have a typo or misworded my comment I can adjust it to say my true opinion
Delete Comments

As a logged-in user, I want to be able to delete a comment I have left
When I'm on the '/photos/:photoId' pages:
I can delete any of the comments I have created on the image I am seeing
So in the scenario I changed my mind about something I had said, I can remove it from the image I am on.
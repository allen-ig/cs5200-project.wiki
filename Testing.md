### Some comments
As we are not pro for web dev, some of the functionalities might perform weird or not that elegantly on the front end. If you have any issues, we encourage you to test the endpoints through postman or kindly contact us. Some changes may not be displayble through the UI (e.g. see the movie updates after manager updates a movie) because data that feeds the detail is from public data. The changes to movie in our own database is not reflected this way, so we encourage you to always check the data in the database. 

# Detailed Steps
### A user related to another user: 
A user recommends the website to another user(A user is another user's recommender).
Via Postman, send a POST request to `http://localhost:8080/api/user/create/{recommender_id}` and the request body would a user object.
### A user searches for a list of domain objects that match a criteria.
Type title of a movie in the input field and hit serach to search for movies with a title.
### A user views details of a particular domain object listed in the search results.
Clicking on a particular movie displays more details of the movie in the result list.
### A user views all domain objects related to the user.
Assuming you are logged in, the upper right corner would be a link to the user's profile page. Then you will find all reviews the user has. 
### A user views all other users related to the user.
A user sees all the user recommended by the user automatically by going to the user's profile page
### A user related to a domain object.
A user reviews a movie by typing comment message, choosing a emotion and choosing a rating. 
### A domain object related to another domain object.
A movie can have many actors. From movie's detail page, you can click one of the actors names to go to the actor's detail page. (Some actor may not exist because we used two different public apis. There could be some discrepancy)
### An admin creates a user
After logging in as an admin, click the upper right corner link to go to the admin console. Type in username, password etc. in the corresponding input field then click `create user`. Please choose unique usernames. We recommend you to check ids in the DB before do this. 
### An admin lists all users
There is a button to do this in the admin console
###  An admin edits/updates a particular user
Similar to user creating, instead of `create user` button, click `update user`. But make sure you include the right user id and choose a unique username. 
###  An admin removes a user
Similar to user creating, instead of `create user` button, click `delete user`

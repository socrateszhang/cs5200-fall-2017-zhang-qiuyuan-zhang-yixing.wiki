# Testing

* Set up
   * clone project onto local directory, configure it to be a JPA project
   * in src/META-INF/persistence.xml, update user, password and database url 
   * user TestDaos.main() to add some initial data to database
   * link project with a tomcat server
   * run on server http://localhost:8080/JPAMOVIES

* Test

	[1](#1). A user related to another user
    * Careful - The video seems to be cutting of the bottom few line of pixels of the screen
     * [video demo click here](https://youtu.be/8sp5Dkp-82o?t=1m42s)
	* User likes another user. Login as alice/alice from home page, click into a movie listed, see a list of comments on the movie detail page, click on one of the users, and click on like.  Go to back to home page, go to alice's profile page, shows a list of liked people at the bottom
    
	[2](#2). A user searches for list of domain objects that match a criteria
     * [video demo click here](https://www.youtube.com/watch?v=35wg9SMzd5M&index=2&list=PLlyJlZfnumvQXnCIT0_lonmLPk9rqEGnr)
	* On homepage, in the search bar, search fo Blade Runner, you can the the result contains blade runnder movie detail from database, as well as one result from IMDB api search.

	[3](#3). A user views details of a particular domain object listed in the search results
     * [video demo click here](https://youtu.be/35wg9SMzd5M?t=57s)
	* Click on a movie listed on home page, you can see details of it with description, ratings, and list of comments.

    [4](#4). A user views all domain objects related to the user, e.g., a critic sees all their movie reviews listed in their profile page
     * [video demo click here](https://www.youtube.com/watch?v=XUAb9NLt5hE&list=PLlyJlZfnumvQXnCIT0_lonmLPk9rqEGnr&index=3)
	* Login in as charlie/charlie, go to profile page from home page, can see a list of comments, movie's producer created and can edit them.
        
    [5](#5). A user views all other users related to the user
     * [video demo click here](https://youtu.be/8sp5Dkp-82o?t=2m37s)
	* User can like other users, and see a list of liked users at the bottom of their profile page. From there, the user can click on any of them and view all other user's proile page, see their comments, ratings on new movies

    [6](#6). A user related to a domain object
     * [video demo click here](https://youtu.be/8sp5Dkp-82o?t=11s)

	* A user can comment on many movies. Click any movie from database on the home page, a registered user can leave comments below movie details.

	[7](#7). A domain object related to another domain object
    * [video demo click here](https://youtu.be/3arNGDOBDvE?t=2m43s)

	* A movie contains a list of directors and a list of actors. Login in as admin/admin, you can edit any movie in the database from profile page and add, remove any actors, directors from it. 

	[8](#8). An admin creates a user [9](#9). An admin lists all users [10](#10). An admin edits/updates a particular user [11](#11). An admin removes a user 
    * [video demo click here](https://www.youtube.com/watch?v=3arNGDOBDvE&list=PLlyJlZfnumvQXnCIT0_lonmLPk9rqEGnr&index=6)
	* Login as admin, on homepage, go to admin profile page, can see a list of users, can create new one given user name and email address. Click into a user to edit password, update user information. Click delete to delete user.

	 
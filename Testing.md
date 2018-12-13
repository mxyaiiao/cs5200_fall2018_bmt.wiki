# Project Requirement Testing
This page is intended to provide detailed steps to test our application.

## A user related to another user
* Login as a user, e.g. charlie.
* Head to another user's profile page, e.g. bob.
* Click `Follow` button to follow the user.
* A `Successfully followed bob.` message will pop up and user `charlie` is now related to user `bob`.

## A user searches for a list of domain objects that match a criteria
* Head to the homepage.
* Type in your keyword in the search bar.
* Hit the `search` button.
* You will be directed to the result list.

## A user views details of a particular domain object listed in the search results
* Click either of the results if any.
* You will be directed to its detail page.

## A user views all domain objects related to the user
* Head to a user's profile page.
* All posts of this user are listed below, if any.

## A user views all other users related to the user
* Head to a user's profile page, e.g. bob.
* On the right side of `Follow` button you can see links `Followers` and `Following`.
* Clicking on `Followers` will direct you to bob's followers list.
* Clicking on `Following` will direct you to bob's following list.

## A user related to a domain object
* Login as a user, e.g. bob.
* Click `Blog` button on the right top of the page.
* Edit the title and content of your new post.
* Hit `Post` and your new blog is posted.
* You can also save it as draft by clicking `Save as draft`.

## A domain object related to another domain object
* Login as a user, e.g. bob.
* Click any post you see from the homepage.
* Scroll down to the bottom.
* Edit your comment.
* Hit `Post` button and a new comment from you is left for the author.

## An admin creates a user
* Login as admin/admin.
* Head to localhost:5000/admin
* Click `User` at the top.
* Click `Create` link.
* Edit credentials and other profiles.
* Hit `Save` button and a new user is created.

## An admin lists all users
* Login as admin/admin.
* Head to localhost:5000/admin
* Click `User` at the top.
* All records of users are listed here.
* You can also find a particular user by typing your keyword in the search bar on the right side.

## An admin edits/updates a particular user
* Login as admin/admin.
* Head to localhost:5000/admin
* Click `User` at the top.
* Locate your target user and click the pencil icon. Not the trash can icon. 
* Update user's profile and hit `Save` button, and the particular user is updated.

## An admin removes a user
* Login as admin/admin.
* Head to localhost:5000/admin
* Click `User` at the top.
* Locate your target user and click the trash can icon.
* Click `OK` in the pop-up message.
* The user will be deleted in the database.

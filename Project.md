## Project Description
Collaborative discussion is of vital importance in achieving critical thinking and helping students learn effectively and efficiently.
Thanks to the Internet we have plenty of great online Q&A platforms for students and their instructors.
But despite their convenience, students may also facing significant privacy concerns from those platforms.
The aim of our project is not only to provide yet another institutional LMS, but also give a possible solution for institutions to protecting student data privacy. 
After all, once the LMS is run and maintained only by institution itself, students are less vulnerable to data breach by third party vendors behind the scenes. 

As the development goes on, our application has been slightly different from it initial design and relative data model is also updated.
Besides the basic blog function, our system can also be used as Q&A platform.


## Domain 
Our project is now based on the domain of blog system.
Potential domain objects include:
* Blog
* Post
* Draft
* Comment
* Notice

Registered user can post his own blog or save as drat if unfinished. A post can be commented by other users. The entire system has a notice which can be edited with privilege.

## User Groups
We have four kinds of potential users, plus system Admin.
* User
* Noticer
* Monitor
* Moderator
* Admin

The privileges of basic registered user include posting and editing blog, leaving comments to other posts, following/unfollowing other users and sending private message. Noticer/Monitor/Moderator also has these privileges.

Noticer can view all users and add a notice to entire system.

Monitor can also view all users, including their posts and comments. A monitor can delete any post or comment to avoid improper contents.

Moderator can view all users, posts and comments, delete any post or comment, and add a notice to entire system. 

Administrator can administer all types of users, all domain objects, and all relationships in between.

We assign limited access to anonymous visitors. 
They can only view the blog articles, but are restricted from posts and comments.

## API Usage
User may search for specific discussions with key words. 
A summary of the search results will return and user can navigate to a detail page.
We embed [Google Custom Search Engine][cse](CSE) to accomplish such goal.
Users can search interested posts and direct to them.

We use [Gravatar][gravatar] API to provide avatar to the user. 
If a registered user set up his/her avatar at Gravatar, we will retrieve it and use in our entire application. 

We embed a MIT licensed [Markdown editior][md] to provide content editor for our uesr. 
This is a very powerful editor and can enable users type & post as they want.



[cse]: https://developers.google.com/custom-search/
[gravatar]: https://www.gravatar.com
[md]: https://github.com/pandao/editor.md
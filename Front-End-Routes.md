### /signup
  - Sign up page: This page displays a signup form.
    - GET/signup
    - POST/signup

### /users/login
  - Login page: This page displays a login form.
    - GET/login
    - POST/login

### /users/logout
  - Login page: This page displays a login form.
    - GET/login
    - POST/login

### /users/demo
  - Sign up page: This page displays a signup form.
    - GET/signup
    - POST/signup

### /
  - This page displays the signup, login, or demo options.
    - GET/

### /newsfeed
  - This page displays all the most recent articles, navigation bar, and footer.
    - GET/newsfeed

### /articles/:id
  - This will pull an individual article to:
    - This page displays the navigation bar operations, specific article, author, stamps, comments and footer. 
      - GET/articles/:id
    - If user is logged in and author of article, they can delete said article.
      - POST/articles/:id/delete
    - In each article users can dynamically comment on an article. 
      - POST/articles/:id/comments
    - In each article users can dynamically like or unlike an article. 
      - POST/articles/:id/stamps

### /articles/create
  - This will pull an individual user to:
    - Display a form with title, content, and picture option to create a new article. 
      - GET/articles/create

### /profiles/:id
  - This will pull an individual user to:
    - This page displays the navigation bar operations, profile picture, bio, collection of user's articles, number of stamps and comments on each article, and footer. 
      - GET/articles/:id
    - Logged in User can dynamically follow or unfollow another user.
      - POST/profiles/:id/followers
    - Logged in User can view another User's followers.
      - POST/profiles/:id/penpals

### /about-us
  - This will pull an individual user to:
    - Displays clone-mission statement information about individual developers with a photo, bio, and professional links. 
      - GET/about-us

### Stamps, Comments, Follows
  - Handled in the API documentation. 
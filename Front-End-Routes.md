### /signup
  - Sign up page: This page displays a signup form.
    - GET/signup
    - POST/signup

### /users/login
  - Login page: This page displays a login form.
    - GET/login
    - POST/Login

### /users/logout
  - Login page: This page displays a login form.
    - GET/login
    - POST/Login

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

### /articles/:id/comments
  - Each article has an update and delete button if it belongs to the currently logged in user. Logged in users can also comment or like articles on this page.
    - GET/articles/:id (display article and associated comments. Comments populate WITH associated article.)
    - POST/articles/:id/new-comment (display article and textbox to make comment)
      - redirect (article/:id)
    - DELETE/articles/:id/comments/:id (display comment to delete, confirm yes or no)
      - redirect(/articles/:id)

### /pen-pals/:id
  - Access an individual follower.
    - GET/pen-pals/:id (profile of whichever user, including user profile.)
    - GET/pen-pals/:id/followers (list all user's followers)
    - POST/pen-pals/:id/new-story (creating a brand-new article.)
      - redirect(/articles/:id)
    - POST (follow button at users/:id)
      - redirect(/pen-pal/:id/followers)

### Stamps
  - Handled in the API documentation. 
### /login
  - Login page: This page displays a login form.
    - GET/login
    - POST/Login

### /signup
  - Sign up page: This page displays a signup form.
    - GET/signup
    - POST/signup

### /
  - This page displays the most recent articles, as well as a navigation bar with login/signup or logout buttons. Logged in users can select specific articles to view.
    - GET/(newsfeed of articles.)

### /articles/:id
  - This will pull an individual article to:
    - GET/articles/:id (specific article user's interested in)
    - DELETE/articles/:id/delete (destroying an already existing article)
    - PUT/articles/:id/update(updating an already existing article)
      - reidrect articles/:id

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
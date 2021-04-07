### Users
1. Sign Up
  * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    i. When Im on the /signup page

      1. I would like to be able to enter my email, username, and preferred password ib a clearly laid out form.
      2. I would like the website to long me in upon successful completion of the sign-up form.

    ii. When I enter invalid data on the sign-up form:

      1. I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password.)
      2. So that I can try again without needing to refill forms I entered valid data into.

2. Log In
  * As a registered and authorized user, I want to be able to log into the website via a log-in form. 

    i. When I am on the /login page:
      1. I would like to be able to enter my email and password on a clearly laid out form. 
      2. I would like the website to log me in upon successful completion of the log-up form.
        - So that I can seamlessly access the site's functionality.
    
    ii. When I enter invalid data on the login form:
      1. I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

3. Demo User
  * As a unregistered and unauthorized user, I would like an easy way to find a clear button on the gatewall page to allow me to visit the site as a guest without signing up or logging in.

    i. When I am on the /gatewall page:
      1. I can click on a Demo User button to log me in and allow me access as a normal user.

      2. So that I can test the site's features and functionality without needing to stop and enter credentials.
4. Log Out
  * As a logged in user, I want to log
    out via an easy to find log out button on the navigation bar.

    i. While on any page of the site:

    1. I can log out of my account and be redirected to the gatewall page.

        -  So that I can easily log out to
        keep my information secure.

### Articles
1. Create own articles  
  * As a logged in user, I want to be able to post new articles. 
    
    i. When I navigate to the create article page:
    
    1. So that I can share my thoughts and travel tips with my friends.
2. Viewing Articles
  * As a logged in user, I want to be able to view a selection of my most recent articles and its associated comments and likes. 
  
    i. When I am on my **/user/:id** 

    1. I can view the content of any  article, as well as the associated comments and likes.  

        * So that I can read and interact with the thoughts and travel tips of anyone, and add my own thoughts and tips in the comments. 
3. Updating User Articles.
  * As a logged in user, I want to be able to edit my own articles by clicking an edit button associated with the article.

    i. When viewing the article at **/articles/:id**.

    1. I can click the edit button to make permanent changes to my article. 
    
        * So that I can fix any errors I make in my articles.
4. Deleting Own Articles
  * As a logged in user, I want to be able to delete my article by clicking a delete button.

    i. When I am on the /articles/:id

      1. I can click Delete to permanently delete an article I have posted. 
      2. So that when I realize I should not have publicly said something, I can easily remove it.

### Comments  
1. Create Comments  
  * As a logged in user, I want to be able to post comments on articles only. 

      i. When I am on the /articles/:id page.  

      1. I can write and submit a comment on articles. 
      * So that I can share my thoughts and travel tips with my friends. 
2. Viewing comments
  * As a logged in user, I want to be able to view any comments and likes on an article.

    i. When I am on any /articles/:id page
      
    1. I can view all associated comments and stamps.
    *  So That I can read other peoples thoughts and travel tips.
3. Deleting Comments
  * As a logged in user, I want to be able to delete my comment by clicking a delete-button. 

    i. While on /articles/:id 

    1. I can delete my comment I have posted.
      * So that I can remove my comments associated with an article. 


### Stamps 
1. Create Stamps
  * As a logged in user, I want to be able to put stamps on articles.

    i. When I am on the /articles/:id

    1. So I can put a stamp on an article. 
    * So that I can share appreciation for the travel tips of my friends.

2. Viewing Stamps
  * As a logged in user, I want to view how many stamps an article has. 

    i. While on any article of the site on the /articles/:id

    1. I can view number of stamps that and article has gotten.  
    * So that I can see the appreciation from the Travelscape community.

3. Deleting Stamps
  * As a logged in user, I want to be able to remove my stamp by unsticking my stamp icon associated with the article anywhere that article appears.

    i. While on /articles/:id

    1. I can unstick my stamp I have put.
    * So that I can remove my stamp from the associated article. 

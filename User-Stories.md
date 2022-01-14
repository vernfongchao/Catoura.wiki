# User story 0: Signing up

As a non authorized user I should be able to create an account.
	I want to have my own personalized account and question feed as well as being able to post questions/answers/comments/topics

As a non authorized user who doesn't have an account I should have a link to the sign up form.

When signing up I should be prompted to enter a first name, last name, username, email address, password, confirm password and a button to submit and redirect to the home feed page. 

If I unsuccessfully try to sign up. It should refresh the page with the info already semi filled and then have an array of errors listed.

I want to feel like my account is safe so if i shouldn't be able to create my account with false information nor having my account being able to be logged into with false information.


When signing up i should be prompted to choose a few topics

# User Story 1: Login

As an unauthorized user, I want to be able to login to the website 
As a user i want to login so i have my own personalized question feed and ask questions

Once Logged in, i should have a link to be able to update my information. 
As a user I wanted to update my information because not everything would be updated from since i created my user

As a user, I should have an option to delete my account in my edit page. 
As a user I want to be able to delete my account if I feel like I no longer want to use this app.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.


# User Story 2: Questions

Create: As an authorized user I should be able to post questions.
	If I have a question that I can't answer myself or through research. If possible I would like to see if other people would have answers to my question.

As an non- authorized user If I try to post a question I should be routed to the default home page that will display to either log in or sign up.
	Asking a question is a user function so i should sign up/ login to be able to post question

View: As an authorized or non-authorized user I should be able to see questions, answers and comments. 
	Even if I'm not logged in, if I see a question that's already been asked I wouldn't need to go and post the same questions.
	
Update: As an authorized user I should be able to edit my questions.
	If there's a mistake or if there's new information I may have about my question I should be able to change it.

Delete: As an authorized user I should be able to delete my questions
	As a user if I ask a stupid question i should be able to delete it.


# User Story 3: Answers
As a logged-in user I want to be able to reply to questions other Users have posted in order answer their doubts, add details to the question if I also have the same doubt, or support other answers a question might already have.
As a logged-in user I want to be able to see a list of my answers with questions they belong to, so I can navigate to those especific questions.
As a logged-in user I want to be able to edit or delete answers I have posted.
As a logged-in user I will be able to upvote or reply to any answer I’d like to. 

How do users submit an answer?
One in the question homepage there should be a button to get the form to answer-form

Where do users get redirected after submitting an answer?
/question/id(\\d+)
What routes should we use for answers?
‘/answer’

What happens when a logged out user tries to answer?
/users/login
Redirect back to /question:id(\\d+)


# User Story 4: Topics
As a logged in User, I want to be able to view and click on a Topic to view questions related to the Topic. 

How are topics displayed to all users?
As a logged in User, my homepage will display a list of Topics that were pre-selected on the left of the page. I will be able to add a topic to the pre-selected group of topics on the left. 
As a logged in User, If I want to see all topics, I would navigate to /topics which will display a list of links pertaining a route to /topics/:id(\\+d)/questions

When viewing a question:
A pre-selected group of topics (for the Logged-in or Logged-out User) will be listed on the left, and a list of Related Topics will be listed on the right.

When posting a question:
	The website will prompt me to attach a Topic to the question. This way the topics will be assigned to the questions. 

How are topics assigned to answers?
Answers will have the same topic to the question in which they are pertaining to.

When navigating to a page with a topic that does not exist, it will display a Page Not Found. 

# User Story 5: Search Bar

Create
	As a logged in or out User I want to be able to be able use a search bar
When I am on the questions and/or answers page. Search page?
I can write and submit a new search query
So that I can find questions I am interested in
So I can see a history of my previous searches

Read
	As a logged in or out User, I want to be able to view a selection or list of answers/questions
When I’m on the search page
I can view 10 of the most recently posted questions based on a query
So that I can read and interact with the questions and answers of helpful stray cats on specific questions/answers

Update
	As a logged in User, I want to be able to change my search query (possibly just considered another create request)
When I’m on the search page
I can edit a search history to searches that I have made
So I can have an accurate representation of my question/answer searches

Delete
As a logged in User, I want to be able to delete my search query history.
When I am on the search page
I can view 10 of my most recent searches
So that I can, as a private minded cat, delete my search history






# User Story 6: Upvotes


As a user I want to be able to upvote or downvote question and/or answers 
Bonus: also to comments
	As a user I want to upvote or downvote based on the quality or the importance of the question. If I upvote a question it is because I feel like that question is the same question I have or because I feel like this question is important and should be answered.

As a non user and i see a question or answer i want to vote, i will be prompted to signup/login
	This is a feature to users so if you want to vote you have to be a user

As a user or non user I should be able to see upvotes and downvotes to a question or answer.

As a user I want to be able to change or remove my vote
	If I misclicked or want to change how I feel about this question or answer I should be able to change it.

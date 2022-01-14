MVP - Feature List

Catoura, a Quora clone, is a websit for cats to post questions, answer questions, and engage in light discussion.

### 1. New account creation, log in, log out, and guest/demo login

 - Users can sign up, log in, and log out.
 - Users can use a demo log in to try the site.
 - Users can't use certain features without logging in (like posting questions/comments/answers).
 - Logged in users are directed to their profile page which displays their questions.
 - Logged out users are directed to a page displaying several recent/popular questions


### 2. Questions
 - Logged-in Users can post questions
 - Logged-in Users can get their history of questions
 - Logged-in Users can edit/remove their question
 - All Users can read questions

Bonus Feature:
 - Forum can include pictures




3. Answers
	Logged in Users can post answers
	Logged In or Out users can get answers?? (maybe the same as get    /questions/:id)
	Logged in Users can edit/remove answers
	
3.5 Comment to Answers
	Logged in Users can post comments to answers
	Logged In or Out users can get a path to comments made to answers
	Logged in Users can edit/remove comments

	Bonus: Protected comments (jwt)

4. Topics/Tags
	Logged in users can add a predefined tag to their own questions
	Logged in users can remove their own tags to their own questions
	All users can click on a topic/tag to view a list of questions that has that topic/tag
	Logged in users can assign and/or create a tag to a question	


5. Search Questions
	Search bar in nav
	When you click search get req to path = (/questions)
	
	Users can get /questions/:id

Bonus: Upvotes, order questions by popularity
Bonus: Replies to comments

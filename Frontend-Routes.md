# User-facing routes

Frontend Routes:

## [/](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#)
Landing Page
This page displays a landing page to sign up or login

* **_GET /_**

## [/login](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#login)
Login page
This page displays a login form

* **_GET /login_**
* **_POST /login_**

## [/signup](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#signup)
Sign-up Page
This page displays a sign-up form

* **_GET /signup_**
* **_POST /signup_**

## [/questions](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#question)
Question Page
This page displays a list of questions that have been made recently

* **_GET /questions_**
* **_GET /questions/:id_**
* API routes
    * **_POST /questions/_**
    * **_PUT /questions/:id_**
    * **_DELETE /questions/:id_**

## [/questions/new](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#questionsquestion-form)
Question Form Page
A page that displays a form to create a new question

* **_GET /questions/new_**
* **_POST /questions_**

## [/questions/:id](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#questionsid)
This is a question's detail page.

* **_GET /questions/:id_**
* **_PUT /questions/:id_**
* **_DELETE /questions/:id_**
* **_POST /comments_**
* **_PUT /comments/:id_**
* **_DELETE /comments/:id_**
* **_POST /questionvotes_**
* **_DELETE /questionvotes/:id_**
* **_POST /answervotes_**
* **_DELETE /answervotes/:id_**
* API routes
    * **_POST /answers_**
    * **_PUT /answers/:id_**
    * **_DELETE /answers/:id_**

## [/topics](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#topics)
This page displays a list of topics

* **_GET /topics_**
* **_GET /topics/:id_**
* **_DELETE /topics/:id_**

## [/topics/new](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#topicsnew)
Topic form page
This will be a page to create a new topic
* **_GET /topics/new_**
* **_POST /topics_**

## [/topics/:id](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#topicsid)

This page displays a list of questions associated to a topic

* **_GET /topics/:id_**
* **_GET /questions/:id_**



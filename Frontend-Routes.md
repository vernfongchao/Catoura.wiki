# User-facing routes

Frontend Routes:

## [/](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#)
Landing Page
This page displays a landing page to sign up or login

* **_Get /_**

## [/login](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#login)
Login page
This page displays a login form

* **_Get /login_**
* **_Post /login_**

## [/signup](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#signup)
Sign-up Page
This page displays a sign-up form

* **_Get /signup_**
* **_Post /signup_**

## [/questions](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#question)
Question Page
This page displays a list of questions that have been made recently

* **_Get /questions_**
* **_Get /questions/:id_**
* API routes
    * **_Delete /questions/:id_**

## [/questions/new](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#questionsquestion-form)
Question Form Page
A page that displays a form to create a new question

* **_Get /questions/new_**
* **_Post /questions_**

## [/questions/:id](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#questionsid)
This is a question's detail page.

* **_Get /questions/:id_**
* **_Put /questions/:id_**
* **_Delete /questions/:id_**
* **_Post /comments_**
* **_Put /comments/:id_**
* **_Delete /comments/:id_**
* **_Post /questionvotes_**
* **_Delete /questionvotes/:id_**
* **_Post /answervotes_**
* **_Delete /answervotes/:id_**
* API routes
    * **_Post /answers_**
    * **_Put /answers/:id_**
    * **_Delete /answers/:id_**

## [/topics](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#topics)
This page displays a list of topics

* **_Get /topics_**
* **_Get /topics/:id_**
* **_Delete /topics/:id_**

## [/topics/new](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#topicsnew)
Topic form page
This will be a page to create a new topic
* **_Get /topics/new_**
* **_Post /topics_**

## [/topics/:id](https://github.com/vernfongchao/Catoura/wiki/Frontend-Routes#topicsid)

This page displays a list of questions associated to a topic

* **_Get /topics/:id_**
* **_Get /questions/:id_**



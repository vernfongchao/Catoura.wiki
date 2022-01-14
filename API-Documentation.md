This is the API page

# API-Routes

These routes are designed to only change the DOM without needing to refresh the page to create a single-page-app-like feel for the user for specific features.

## /questions
When in the questions page, The user can delete a question that they have made and update the list to delete without needing to refresh the page
* **_DELETE /questions/:id_**

## /questions/:id
When in a specific question page, The user can add, delete, or update their answer they have made to a specific question without needing to refresh the page. The user can also add, delete, or update their comments made to an answer. The user can also add, delete, or update their like towards an answer

* **_POST /answers/:id_**
* **_PUT /answers/:id_**
* **_DELETE /answers/:id_**
* **_POST /comments/:id_**
* **_PUT /comments/:id_**
* **_DELETE /comments/:id_**
* **_POST /upvote_**
* **_DELETE /upvote_**
* **_POST /downvote_**
* **_DELETE /downvote_**


Database Schema

cats
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| firstName | string | not null |
| lastName | string | not null |
| email | string | unique, not null |
| hashedPassword | string | not null |
| favFood | string | not null |
| created_at | timestamp | not null |

questions
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| title | string | not null |
| content | string | not null |
| user_id | int | ref: > cats_id |
| created_at | timestamp | not null |

answers
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| content | string | not null |
| user_id | int | ref: > cats_id |
| questions_id | int | ref: > questions_id not null |

topics
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| title | string | not null |
| user_id | int | ref: > cats_id |

questiontopics
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| question_id | int | ref: > questions _id not null |
| topic_id | int | ref: > topics_id |

comments
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| user_id | int | ref: > cats_id not null |
| answer_id | int | ref: > answers.id |

replies
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| content | string | not null |
| user_id | int | ref: > cats.id |
| comment_id | int | ref: > comments.id |

questionupvote
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| user_id | int | ref: > cats_id not null |
| question_id | int | ref: > questions.id |

questiondownvote
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| user_id | int | ref: > cats_id not null |
| question_id | int | ref: > questions.id |

answerupvote
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| user_id | int | ref: > cats_id not null |
| answer_id | int | ref: > answers.id |

answerdownvote
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| user_id | int | ref: > cats_id not null |
| answer_id | int | ref: > answers.id |

topics
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | pk, increment, not null |
| title | string | ref: > answers.id |
| user_id | int | ref: > cats_id not null |

Welcome to the express-template wiki!

Express 5 migration notes

- .patch('/update/:table/id?' =>  .patch('/update/:table{/:id}'
- wildcard cannot be '*', must user :wildcard
- check which libs are not ready e.g. express-jsdoc-swagger

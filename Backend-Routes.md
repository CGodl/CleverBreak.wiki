#Backend Routes

## HTML
* `GET` `/ StaticPagesController#root`

## `users`
* `GET` `/api/users` - Goes to the main page for the user. Displays the dashboard, active expenses
* `SHOW` `/api/users/:user_id` - Displays page for `user` associated with `user_id`
* `POST` `/api/users` - Sign up page for new users

## `session`
* `POST` `api/session` - Enables logged in status for `users`
* `DELETE` `api/session` - Logged out status for `users`

## `bills`
*  `GET` `api/users/:author_id/bills` - Gets a list of bills associated with the user
*  `GET` `api/users/:author_id/bills/id` -Gets a specified bill associated with the user
*  `POST` `api/bills` - Posts bill
*  `DELETE` `api/bills/:id` - Deletes bill at id
*  `PATCH` `api/bills/:id` - Edits a bill at id 

## `comments`
*  `GET` `api/users/author_id/bills/:bills_id/comments` - Gets a list of comments associated with a bill
*  `POST` `api/users/author_id/bills/:bills_id/comments` - Posts a comment under the bill referenced in bills_id
*  `DELETE` `api/comments/:id` - Deletes a bill under the user referenced in bills_id
*  `PATCH` `api/comments/:id` - Edits a bill at id under the user referenced in bills_id

## `groups`
* `GET` `api/users/:author_id/groups` - Gets groups associated with the user
* `GET` `api/users/:author_id/groups/id` - Gets specific group
* `POST` `api/groups` - Creates a new group under the author_id
* `DELETE` `api/groups` - Deletes a group




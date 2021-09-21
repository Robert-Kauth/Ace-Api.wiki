## `/login`

**Login Page**

This page displays a login page with a separate demo button to access site as a logged in demo user
* `GET /login`
* `Post /login`
* `POST /login/demo`

## `/signup`

**Sign Up Page**

This page displays a login page
* `GET /signup`
* `Post /signup`
* `POST /signup/demo`

## `/`
This page displays home, which will display ten random APIs. For logged in users, it will also display their Toolboxes
* `GET /`

## `/apis/:id`
This page displays info about a specific api, including a button to delete a user's review
* `GET /apis/:id`

## `/create-toolbox`
This page displays a form to create a custom toolbox
* `GET /create-toolbox`
* `POST /create-toolbox`

## `/users/:toolboxId`
This page displays a user's custom toolbox contents
* `GET /users/:toolboxId`
* `POST /users/:toolboxId` <-- for toolbox name edit

## `/apis/:id/createreview`
This displays a form to create a review for a specific API
* `GET /reviews/create`
* `POST /reviews/create`

## `/reviews/:id/update`
This page allows a user to modify reviews
* `GET /reviews/:id/update`
* `POST /reviews/:id/update`





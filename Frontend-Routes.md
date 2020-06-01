## Frontend Routes 
Components:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Sidebar`
    * `Footer`

The following will render components between the NavBar and Footer:
* `/`
  * `Splash`
* `/signup`
  * `/signupForm`
* `/login`
  * `/loginForm`
* `/dashboard`
  * `billsIndex`
* `/users/userId`
  * `profileComponent`
* `billsIndex`
  * `bills/id`
    * `bills/id/comments`
* `/groups`
  * `groups/history`
  * `groups/friendsIndex`
* `/friendsIndex`
  * `friends/id`
    * `friends/id/bills`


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
  * `billItems`
    * `bills/id/comments`
* `/groups`
  * `groupsComponent`
    * `groups/history`
    * `groups/friendsIndex`
* `/friendsIndex`
  * `friendsComponent`
    * `friends/id`
      * `friends/id/bills`


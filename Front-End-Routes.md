Our components are organized as follows:

Root
App
NavBar
(main component goes here)
Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
 Splash
* /login
 SessionForm
* /signup
 SessionForm
* /timeline
 PostIndex
* /
PostIndexItem
* /users/:userId
 ProfileComponent
 PostIndex
 PostIndexItem
* /post/new
 PostForm
* /post/:postId
 PostShow
* /post/:postId/edit
 PostForm



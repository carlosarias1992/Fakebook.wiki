Our components are organized as follows:

* `Root`
  * `App`
    * (main component goes here)

The following routes, defined in App, will render their respective components:

* `/`
  * `Splash`
* `/login`
  * `Splash`
* `/signup`
  * `Splash`
* `/feed`
  * `NavBar`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
      * `CommentsIndex`
        * `CommentsIndexItem`
  * `StoriesIndex`
    * `StoryIndexItem`
  * `HighlightsIndex`
    * `HighlightsIndexItem`
  * `AdIndex`
    * `AdIndexItem`
* `/users/:userId`
  * `Profile`
    * `FriendsIndex`
      * `FriendsIndexItem`
    * `PhotosIndex`
      * `PhotosIndexItem`
    * `PostIndex`
      * `PostIndexItem`
        * `CommentsIndex`
          * `CommentsIndexItem`
    * `Cover`
      * `ProfilePicture`
    * `PostForm`
* `/posts/:postId`
  * `PostShow`
    * `CommentsIndex`
      * `CommentsIndexItem`
  * `FriendRequestsIndex`
    * `FriendResquestsIndexItem`
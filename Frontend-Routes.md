Our components are organized as follows:

* `Root`
  * `App`
    * (main component goes here)

The following routes, defined in App, will render their respective components:

* `/`
  * Will render `LoggedOut` component if user is not logged in. Otherwise, it will render the `feed` component.
* `/login`
  * `LoggedOut`
* `/signup`
  * `LoggedOut`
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
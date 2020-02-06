# Frontend Routes

Component Hierarchy:
* `Root`
  * `app`
    * `Sidebar`
    * (Main Component Here)

These `routes` will render whenever the path matches.

* `/` - Home page (must be exact)
  * `VideoIndex` - Horizontal View
* `/register` - Signup Page
  * `UserForm`
* `/login` - Login Page
  * `UserForm`
* `/videos/new` - Create New Video
  * `VideoIndex`
* `/videos/:video_id/edit` - Video Edit Page
  * `VideoForm`
* `/videos/:video_id` - Video Page
  * `VideoShow` 
    * `VideoPlayer`
    * `VideoInfo`
    * `CommentsSection`
  * `VideoIndex` - Vertical View
* `/channel/:user_id` - A User is also a Channel. This will show the `:user_id`'s videos
  * `VideoIndex` - User's Videos Only
# Frontend Routes

Component Hierarchy:
* `Root`
  * `app`
    * `Sidebar`
    * (Main Component Here)

These `routes` will render whenever the path matches.

* `/` - Home page (must be exact)
  * `VideoIndex` - Horizontal View (`Bonus:` Recommendations and Subscriptions)
* `/video/new` - Create New Video
  * `VideoForm`
* `/video/:video_id/edit` - Video Edit Page
  * `VideoForm`
* `/video/:video_id` - Video Page
  * `VideoShow`
    * `VideoPlayer`
    * `VideoInfo`
    * `CommentsSection`
  * `VideoIndex` - Vertical View (`Bonus:` Recommendations)
* `/channel/:user_id` - A User is also a Channel. This will show the `:user_id`'s videos
  * `VideoIndex` - User's Videos Only
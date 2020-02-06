# Backend Routes

***

### HTML
* `GET / StaticPagesController#root` - Root Page (will be overwritten in frontend)

### API Endpoints
`users`
* `POST /api/users` - Create User
* `PATCH /api/users/:user_id` - Edit User Information (Authorized User Only)
* `DELETE /api/users/:user_id` - Delete Account (Authorized User Only)

`session`
* `POST /api/session` - Sign In
* `DELETE /api/session` - Sign Out

`videos`
* `GET /api/videos` - All Videos
* `POST /api/videos` - Upload Video
* `GET /api/videos/:video_id` - Watch Video
* `PATCH /api/videos/:video_id` - Edit Video (Authorized Users Only)
* `DELETE /api/videos/:video_id` - Remove Video (Authorized Users Only)

`comments`
* `GET /api/videos/comments/` - Get Comments for Video
* `POST /api/comment/` - Create New Comment
* `PATCH /api/comment/:comment_id` - Edit Comment (Authorized Users Only)
* `DELETE /api/comment/:comment_id` - Delete Comment (Authorized Users Only)

`likes`
* `GET /api/videos/:video_id/likes` - Get all the likes for a video_id
* `GET /api/comments/:comment_id/likes` - Get all the likes for a comment_id
* `POST /api/likes` - Like/Dislike from Likeable Items
* `DELETE /api/likes/:like_id` - Remove Like/Dislike

`Note: Maybe make it so a user can like another user (kind of like a subscription in YouTube)`


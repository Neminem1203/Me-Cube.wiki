# State Shape

```
{
	entities: {
		comments: {
			1: {
				comment: "first",
				video_id: 1,
				response_to: null,
				commenter_id: 2,
			},
			2: {
				comment: "stfu",
				video_id: 1,
				response_to: 1,
				commenter_id: 1,
			},
			3: {
				comment: "second",
				video_id: 1,
				response_to: 1,
				commenter_id: 3,
			},
			4: {
				comment: "hunter2 you in the hunter2",
				video_id: 2,
				response_to: null,
				commenter_id: 3,
			}
		},
		likes: {
			1: {
				like_dislike: true,
				likeable_id: 1,
				likeable_type: "video",
				user_id: 2,
			},
			2: {
				like_dislike: false,
				likeable_id: 1,
				likeable_type: "comment",
				user_id: 1,
			},
			3: {
				like_dislike: true,
				likeable_id: 1,
				likeable_type: "comment",
				user_id: 3,
			},
			4: {
				like_dislike: false,
				likeable_id: 2,
				likeable_type: "video",
				user_id: 3,
			}
		},
		users: {
			1: {
				id: 1,
				username: "admin",
				video_ids: [1, 3],
			},
			2: {
				id: 2,
				username: "new_user",
				video_ids: [2],
				profile_picture: "https://cdn.onlinewebfonts.com/svg/img_24787.png",
			},
			3: {
				id: 3,
				username: "hunter2",
				video_ids: [],
				profile_picture: "https://i2.kym-cdn.com/photos/images/facebook/001/065/965/989.png",
			}
		},
		videos: {
			1: {
				id: 1,
				title: "testing videos on the site",
				video_url: "https://www.idonthaveafakevideo.com/whatever.mp4",
				description: "Testing out my new site",
				creator_id: 1,
			},
			2: {
				id: 2,
				title: "FIRST VIDEO HAHAHAHA",
				video_url: "https://www.stupidpieceof.com/first.mp4",
				description: "HAHAHAHA i made the first video before an admin could",
				creator_id: 2,
			},
			3: {
				id: 3,
				title: "Testing Video Upload",
				video_url: "https://www.idonthaveafakevideo.com/anothervideo.mp4",
				description: "Testing out functionalities of this site.",
				creator_id: 1,
			}
		}
	},
	ui: {
		loading: true/false
	},
	errors: {
		login: ["Incorrect username/password combination"]
	},
	session: { 
		currentUserId: 1 
	}
}
```
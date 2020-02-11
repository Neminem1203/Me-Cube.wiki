# State Shape

```
{
	entities: {
		comments: {
			1: {
				comment: "first",
				videoId: 1,
				responseTo: null,
				commenterId: 2,
			},
			2: {
				comment: "i regret making this site",
				videoId: 1,
				responseTo: 1,
				commenterId: 1,
			},
			3: {
				comment: "second",
				videoId: 1,
				responseTo: 1,
				commenterId: 3,
			},
			4: {
				comment: "hunter2 you in the hunter2",
				videoId: 2,
				responseTo: null,
				commenterId: 3,
			}
		},
		likes: {
			1: {
				likeDislike: true,
				likeableId: 1,
				likeableType: "video",
				userId: 2,
			},
			2: {
				likeDislike: false,
				likeableId: 1,
				likeableType: "comment",
				userId: 1,
			},
			3: {
				likeDislike: true,
				likeableId: 1,
				likeableType: "comment",
				userId: 3,
			},
			4: {
				likeDislike: false,
				likeableId: 2,
				likeableType: "video",
				userId: 3,
			}
		},
		users: {
			1: {
				id: 1,
				username: "admin",
				videoIds: [1, 3],
			},
			2: {
				id: 2,
				username: "new_user",
				videoIds: [2],
			},
			3: {
				id: 3,
				username: "hunter2",
				videoIds: [],
			}
		},
		videos: {
			1: {
				id: 1,
				title: "testing videos on the site",
				videoURL: "https://www.idonthaveafakevideo.com/whatever.mp4",
				description: "Testing out my new site",
				creatorId: 1,
			},
			2: {
				id: 2,
				title: "FIRST VIDEO HAHAHAHA",
				videoURL: "https://www.stupidpieceof.com/first.mp4",
				description: "HAHAHAHA i made the first video before an admin could",
				creatorId: 2,
			},
			3: {
				id: 3,
				title: "Testing Video Upload",
				videoURL: "https://www.idonthaveafakevideo.com/anothervideo.mp4",
				description: "Testing out functionalities of this site.",
				creatorId: 1,
			}
		}
	},
	ui: {
		modal: ["", "signup", "login"] #these are the possible combinations of what modal is showing#
	},
	errors: {
		login: ["Incorrect username/password combination"]
	},
	session: { 
		currentUserId: 1 
	}
}
```
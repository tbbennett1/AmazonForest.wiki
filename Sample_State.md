```javascript
{
	entities: {
		users: {
			1: {
				id: 1,
				name: "Abby",
				passwordDigest: "1_password_digetst_string",
				sessionToken: "1_session_token_string",
			},
			2: {
				id: 2,
				name: "Brock",
				passwordDigest: "2_password_digetst_string",
				sessionToken: "2_session_token_string"
			}
		},
		items: {
			1: {
				id: 1,
				sellerId: 1,
				title: "cat toy",
				description: "none"
			}
		}
	},
	session: {
		currentUserId: 1
	},
	errors: {
		login: ["Incorrect username/password combination"]
	},
	ui: {
		loading: true / false
	},
}
```
# Suggestions 

Suggestions are made through GET `/matches/suggestions`. This endpoint calls the `getExploreList` function. 

## Current implementation
### 1. Retrieve Blocked Users
- Queries the `BlockedUsers` table for:
  - Users blocked by the current user.
  - Users who have blocked the current user.
- Extracts their IDs into an array called `blockedUserIds`.

---

### 2. Retrieve Matches
- Queries the `Matches` table for people that are not eligible to match with the current user (because they already interacted) 

---

### 3. Combine Blocked and Matched Users
- Combines `blockedUserIds` and `matchedUserIds` into a single array called `avoidUserIds`, which are the userIds that we don't want in our suggestions.

---

### 4. Retrieve Eligible Users
- Queries the `Users` table to find users who:
  - Are active
  - Are not hidden 
  - Have an approved profile 
  - Have a non-null profile tag
  - Are not the current user.
  - Are not in the `avoidUserIds` list.

---

### 5. Matchmaking
- If more than one user ID is eligible:
  - Runs a function `matchUsers(user_id, allUserIds)` to apply the matchmaking algorithm. The `matchUsers` function is using openAI to generate the suggestions order. This is where the inconsistency comes from, since there is no set of rules from which chatGPT generates the suggestions. This is the prompt that we are currently using: 
```
let prompt = `I have target person with information about likes, dislikes, and purposes.
  
    Target person Likes: ${targetUser.interests
		.filter((i) => i.type === 'like')
		.map((i) => i.name)
		.join(', ')}
    Target person Dislikes: ${targetUser.interests
		.filter((i) => i.type === 'dislike')
		.map((i) => i.name)
		.join(', ')}
    Target person Purposes: ${targetUser.purposes.join(', ')}

    Then I have list of several people with their likes, dislikes, and purposes. I want to get order of people that best match with
    my target person, sort from best match to lower: `;

	for (const user of compareUsers) {
		prompt += `
            Person with ID=${user.id} Likes: ${user.interests
			.filter((i) => i.type === 'like')
			.map((i) => i.name)
			.join(', ')}
            Person with ID=${user.id} Dislikes: ${user.interests
			.filter((i) => i.type === 'dislike')
			.map((i) => i.name)
			.join(', ')}
            Person with ID=${user.id} Purposes: ${user.purposes.join(', ')}

        `;
	}
```

---

### 6. Fetch User Profiles
- Iterates through the selected IDs (`idSuggestions`) to retrieve detailed profile data using `getProfile` to get the full profile of the user. This function should be improved. 
- Stops retrieving profiles once the `suggestions` list contains 20 users.

## Conclusion 
The inconsistency is mostly because the ranking is based on the chatGPT appreciation of best matches, which is not consistent from query to query. 
Another issue is that GPT models have a tokens limit (number of words per message and memory) of 4096 tokens. This being said, at ~400 users we already exceed the this limit, so our message gets truncated. The result is not what we expected.   

## Suggestions for improvement

### 1. Prompt tweaking
The prompt is not very clear and leaves the 'best matches' concept to chatGPT's appreciation. We can try changing the prompt so that we define more the 'best match' concept, adding details such as the importance of common purposes. At the same time, we should use a lower temperature setting, such as 0.1.

Tried this prompt: 
```
let prompt = `I have target person with information about likes, dislikes, and purposes.
  
    Target person Likes: ${targetUser.interests
		.filter((i) => i.type === 'like')
		.map((i) => i.name)
		.join(', ')}
    Target person Dislikes: ${targetUser.interests
		.filter((i) => i.type === 'dislike')
		.map((i) => i.name)
		.join(', ')}
    Target person Purposes: ${targetUser.purposes.join(', ')}
Then I have list of several people with their likes, dislikes, and purposes. I want to get order of people that best match with
    my target person, sort from best match to lower. 
	Let's have the following scoring system: 
	 - If the targeted user has the same purpose with compared user then it's very important. That should be 5 points.
	 - If the users have somehow similar purposes, then it should be 3 points.
	 - If the targeted user has similar likes or dislikes with the compared user, it's kind of important. Each common like should be 1 point, each common dislike should be -1p
	 - If the targeted has a like that the compared user dislikes, or the compared user has a like that the targeted user dislikes it should be -2 point (negative two)
	Please calculate internally the score and sort this users:
	: `;
....

```

The results were still very inconsistent. Moreover, looks like chatgpt unconsciously cares about the users order. There is also the fact that chatgpt isn't that good at doing math. 

### 2. Use chatgpt to calculate how close are in the meaning the user interests.

### 3. Use own algorithm of matching 





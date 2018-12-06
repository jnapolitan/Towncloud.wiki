### _proposal_
```js
{
  entities: {
      users: {
          1: {
            id: 1,
            email: 'julian.napolitan@fake.com',
            username: 'jnapolitan',
            location: 'Oakland, CA'
            },
          2: {
            id: 2,
            email: 'julie.kerner@fake.com',
            username: 'the_ultimate_k',
            location: 'San Francisco, CA'
            }
          },
      songs: {
          1: {
            id: 1,
            user_id: 2,
            title: "Singing My Heart Out",
            genre: "Showtunes",
            description: "I love showtunes, so this is me singing my heart out! Recorded in my basement in San Francisco."
          },
          2: {
            id: 2,
            user_id: 1,
            title: "Trader Joes Burrito Woes",
            genre: "Death Metal",
            description: "I've been eating Trader Joes burritos every day for lunch since I started App Academy. Here's a death metal song I wrote about it."
          }
        },
      comments: {
          1: {
            id: 1,
            user_id: 1,
            song_id: 1,
            body: "This sounds great. You have an amazing voice!"
          },
          2: {
            id: 2,
            user_id: 2,
            song_id: 2,
            body: "This song hurts my ears. Maybe try a salad for lunch instead?"
          }
        },
      taggings: {
          1: {
            id: 1,
            song_id: 2,
            tag_id: 1
          },
          2: {
            id: 2,
            song_id: 1,
            tag_id: 2
          }
        },
      tags: {
          1: {
            id: 1,
            name: "burritocore"
          },
          2: {
            id: 2,
            name: "dramatic"
          }
      },
      ui: {
         loading: true/false,
         songPlaybackProgressBar: percentComplete
        },
      errors: {
         login: ["Incorrect username/password combination"],
         songSubmissionForm: ["Song title cannot be blank"],
         commentForm: ["Comment body cannot be blank"]
        },
      session: { currentUserId: 1 }
}
```

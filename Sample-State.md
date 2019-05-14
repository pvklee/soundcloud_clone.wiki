```javascript
{
 entities: {
  songs: {
   1: {
    id: 1,
    title: 'Paradise'
    authorId: 10,
   },
   2: {
    id: 2,
    title: 'Wish You Were Here'
    authorId: 20,
    songUrl: 'https://wishyouwerehere.mp3',
   },
  }
  users: {
   10: {
    id: 10,
    username: 'new_order',
    createdSongs: [1],
   },
   20: {
    id: 20,
    username: 'pf',
    createdSongs: [2],
    imageUrl: 'https://userpic.jpg',
   }
  },
  favorites: {
   1: {
    userId: 10,
    songId: 2
   },
   2: {
    userId: 20,
    songId: 1
   },
  }
  comments: {
   1: {
    authorId: 10,
    songId: 2,
    body: 'nice song'
   }
  } 
 },
 ui: {
  loading: true/false
 },
 errors: {
  login: ["Incorrect username/password combination"],
  songForm: ["Song title can't be blank"]
 },
 session: {
  currentUserId: 10
 }
}
```
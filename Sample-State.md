```js
{
 entities: {
    shelves : {
    	1: {
      	id: 1,
        userId: 2,
        shelfName: "has read",
        bookId: [],
      },
      2: {
      	id: 2,
        userId: 2,
        shelfName: "currently reading",
        bookId: [],
      },
      3: {
      	id: 3,
        userId: 2,
        shelfName: "want to read",
        bookId: [],
      },
    },
    books: {
    	1: {
      	id: 1,
        title: "Crime and Punishment",
        author: "Fyodor Dostoyevsky",
        img_url: "/path",
        reviewId: [],
        shelfId: [],
      },
      2: {
      	id: 2,
        title: "Left hand of Darkness",
        author: "Ursula LeGuin",
        img_url: "/path",
        reviewId: [],
        shelfId: [],
      },
    },
    reviews: {
    	1: {
      	id: 1,
        username: "",
        title: "title",
        body: "too hard, didn't read",
        bookId: 1
      },
      2: {
      	id: 2,
        username: "",
        title: "other title",
        body: "enlightening",
        bookId: 2
      },
    },
  },
 session: {
    currentUser: {
      id: 2,
      username: "user1",
      img_url: "/apath/for/img",
      reviewId: [],
      shelfId: [],
    },
  },
 ui: {
    loading: true/false
  },
 errors: {
    session: ["Incorrect username/password combination"],
  },
}
```
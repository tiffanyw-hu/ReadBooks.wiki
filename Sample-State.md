`{`
	`entities: {`
  	`users: {`
    	`1 : {`
      	`id: 1,`
        `username: "user1",`
        `img_url: "/path",`
        `shelf_id: [],`
        `review_id: [],`
      `}`
      `2 : {`
      	`id: 2,`
        `username: "user2",`
        `img_url: "/path",`
        `shelf_id: [],`
        `review_id: [],`
      `}`
    `}`
    `shelves : {`
    	`1: {`
      	`id: 1,`
        `user_id: 2,`
        `name: "has read"`
      `}`
      `2: {`
      	`id: 2,`
        `user_id: 2,`
        `name: "currently reading"`
      `}`
      `3: {`
      	`id: 3,`
        `user_id: 2,`
        `name: "want to read"`
      `}`
    `}`
    `books: {`
    	`1: {`
      	`id: 1,`
        `title: "Crime and Punishment",`
        `author: "Fyodor Dostoyevsky",`
        `img_url: "/path",`
        `review_id: [],`
        `shelf_id: [],`
        `status: true,`
      `}`
      `2: {`
      	`id: 2,`
        `title: "Left hand of Darkness",`
        `author: "Ursula LeGuin",`
        `img_url: "/path",`
        `review_id: [],`
        `shelf_id: [],`
        `status: false,`
      `}`
    `}`
    `reviews: {`
    	`1: {`
      	`id: 1,`
        `user_id: 2,`
        `title: "title",`
        `body: "too hard, didn't read",`
        `book_id: 1`
      `}`
      `2: {`
      	`id: 2,`
        `user_id: 2,`
        `title: "other title",`
        `body: "enlightening",`
        `book_id: 2`
      `}`
    `}`
  `}`
`}`
{
  entities: {
    friendList: {
      1: {
        owner_id: 1,
        list_friends: [1, 4, 9]
      },
     2: {
        owner_id: 2,
        list_friends: [1, 4, 2]
      },
      3: {
        owner_id: 3,
        list_friends: [1, 4, 5]
      },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        authoredComments: [1, 3], 
        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredComments: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    Comments: {
      10: {
        id: 10
        authorId: 11,
        wallId: 1,
      },
      11: {
        id: 11
        authorId: 21,
        wallId: 4,
      },
      12: {
        id: 12
        authorId: 13,
        wallId: 4,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment cannot be blank"],
  },
  session: { currentUserId: 25 }
}
Sample State

{
  entities: {
    posts: {
      1: {
        id: 1,
        imgUrl: "",
        authorId: 1,
        votes: 1,
      }
    }
    users: {
      1: {
        id: 1
        username: "",
        profilePic: "",
      }
    }
    comments: {
      1: {
        id: 1,
        body: "",
        votes: 1,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [""],
    postForm: [""],
  },
  session: { id: 1 }
}

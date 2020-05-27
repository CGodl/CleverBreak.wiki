{
 entities: {
    users: {
       1: {
        id: 1,
        email: jsmith@yomail.com,
        name: "Joseph Smith",
        group_id: [1, 4]
        friend_id: [2]
      },
      2: {
        id: 2,
        email: benpep@yomail.com,
        name: "Ben Pepper",
        group_id: [1]
        friend_id: [1]
      },
    }
    bills: {
      1: {
        id: 1,
        author_id: 1,
        group_id: [1],
        cost: 25.00
        description: "Gas money"
      },
      2: {
        id: 2,
        author_id: 2,
        group_id: [4],
        cost: 500.00
        description: "rent money"
      }
    }
    comments: {
      1: {
        id: 1,
        author_id: 2,
        bill_id: 1,
        text_body: "I owe you nothing bud"
      }
    }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Whoops! We couldn’t find an account for that email address and password."],
    null_input: ["Cannot submit form. Missing information"]
  },
  modal: {
    new_bill: true/false,
    settle_funds: true/false,
    add_friends: true/false,
  }
  session: { currentUserId: 1 }
}


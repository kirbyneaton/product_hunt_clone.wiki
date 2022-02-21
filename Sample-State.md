```javascript
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "Product 1",
        description: "This is a description of Product 1.",
        userId: 6,
        commentIds: [1, 3, 4, 6]
      },
      2: {
        id: 2,
        title: "Product 2",
        description: "This is a description of Product 2.",
        userId: 3,
        commentIds: [9, 12, 14]
      },
      3: {
        id: 3,
        title: "Product 3",
        description: "This is a description of Product 3.",
        userId: 4,
        commentIds: [8, 15]
      }
    },
    users: {
      1: {
        id: 1,
        username: "Hank the Tank"      
      },
      2: {
        id: 2,
        username: "Holly"
      },
      3: {
        id: 3,
        username: "Otis"
      }
    },
    comments: {
        1: {
           id: 1, 
           body: "This is what comment 1 says.",
           userId: 1,
           parentCommentId: null
        },
        2: {
           id: 2, 
           body: "Comment 2 is a reply to comment 1.",
           userId: 2,
           parentCommentId: 1
        },
        3: {
           id: 3, 
           body: "Comment 3 is a reply to comment 2.",
           userId: 3,
           parentCommentId: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modalOpen: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    productForm: ["Product title cannot be blank"], ["Product description cannot be blank"]
  },
  session: { currentUserId: 1 }
}
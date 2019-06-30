```javascript

{
   entities: {
      users: {
         1: {
            id: 1,
            firstName: "Rushil",
            lastName: "Vig",
            email: "rushilvig@gmail.com",
            bio: "",
            birthday: "September 5th, 1968",
            location: "",
            workplace: "App Academy",
            hometown: "",
            relationship: ""
         },
         2: {
            id: 2,
            firstName: "yang",
            lastName: "pengfei",
            email: "yangtheman@gmail.com",
            bio: "",
            birthday: "January 16th, 1987",
            location: "San Fransisco",
            workplace: "Github",
            hometown: "",
            relationship: "Married"
         },
      friends: {
         1: {
            id: 1,
            userOne: 1,
            userTwo: 2,
            relationshipStatus: "request_pending"
         }
      }
      posts: {
         1: {
            id: 1,
            authorId: 1,
            profileId: 1,
            content: "Hello this is my first post"
         },
         2: {
            id: 2,
            authorId: 1,
            profileId: 2,
            content: "Hello Yang"
         }
      },
      comments: {
         1: {
            id: 1,
            postId: 2,
            parentCommentId: null,
            content: "Stop posting on my profile"
         },
         2: {
            id: 2,
            postId: 2,
            parentCommentId: 1,
            content: "Ok"
         }
      }
   },
   session: {
      currentUser: 2
   },
   ui: {
      loading: false
   },
   errors: {
      user: "Incorrect Password"
   }
}


           
            

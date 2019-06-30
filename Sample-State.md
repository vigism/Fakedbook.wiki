```javascript

{
   entities: {
      users: {
         1: {
            id: 1,
            first_name: "Rushil",
            last_name: "Vig",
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
            first_name: "yang",
            last_name: "pengfei",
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
            user_one: 1,
            user_two: 2,
            relationship_status: "request_pending"
         }
      }
      posts: {
         1: {
            id: 1,
            author_id: 1,
            profile_id: 1,
            content: "Hello this is my first post"
         },
         2: {
            id: 2,
            author_id: 1,
            profile_id: 2,
            content: "Hello Yang"
         }
      },
      comments: {
         1: {
            id: 1,
            post_id: 2,
            parent_comment_id: null,
            content: "Stop posting on my profile"
         },
         2: {
            id: 2,
            post_id: 2,
            parent_comment_id: 1,
            content: "Ok"
         }
      }
   },
   session: {
      current_user: 2
   },
   ui: {
      loading: false
   },
   errors: {
      user: "Incorrect Password"
   }
}


           
            

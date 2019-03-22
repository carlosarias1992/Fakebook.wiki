```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        comments_id: [],
        likers_id: [],
        author_id: 5,
        content: "My son is so funny. He is dancing to Bethoven lol",
        publication_type: "public",
        tag_ids: [],
        feeling_id: null,
        background_id: null,
        life_event: null,	
        event_category: null,	
        event_title: null,	
        event_type: null,		
        event_date: null,	
        location_id: null,	
        created_at: "2018-08-11 09:46:39 UTC",
        edited: true,
        photo_ids: [2,3,6],
      }
    },
    comments: {
      20: {
        id: 20,
        comments_id: [3,56,34,87,19],
        likers_id: [3,34,18,39],
        author_id: 7,
        post_id: 12,
        content: "Awesome picture! Love it!!",
        image_url: "images/2016/02/untitled.png",
        tag_ids: [2],
        created_at: "2015-04-12 11:04:44 UTC",
        edited: false,
        parent_id: undefined
      }
    },
    friends: {
      9: {
        id: 9,
        first_name: "Gloria",
        last_name: "Adams",
        image_url: "images/18920454_10213036319611525_8781067349716735087_n.jpg"
      },
      16: {
        id: 16,
        first_name: "Richard",
        last_name: "Simmons",
        image_url: "images/50883596_10217890423241082_3225210845168402432_n.jpg",
        birth_date: "1992-01-03 00:00:00 UTC",
        gender: "M",
        interested_in: "women",
        languages: null, 
        religion: null, 
        political_views: "other",
        about_you: null, 
        name_pronunciation: null, 
        other_names: null, 
        favorite_quotes: null, 
        website: null, 
        joined_date: "2014-06-11 03:51:16 UTC"
      }
    },
    notifications: {
      4: {
        id: 4,
        title: "It's Jasmine Burney's birthday today. Wish her well!",
        type: "birthday",
        read: false, 
        user_id: 8,
        post_id: 3,
        page_url: null,
        created_at: "2017-12-04 11:35:09 UTC"
      } 
    },
  },
  ui: {
    loading: true,
    picture_loading: false,
    modal: "signUpModal"
  },
  errors: {
    login_form: ["Incorrect username/password"],
    sign_up_form: ["First name cannot be blank", "Last name cannot be blank"],
  },
  session: { currentUserId: 31 }
}
```
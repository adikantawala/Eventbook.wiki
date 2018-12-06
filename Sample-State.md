```js
{
  entities: {
    Events: {
      1: {
        id: 1,
        event_date: Mon Jun 02 12:02:39 -0700 2018,
        location: San Francisco,
        description: "Really fun party with cool people"
        price: "Free"
        category_id: 1
      }
    },
    users: {
      1: {
        id: 1,
        username: "demo_user",
        first_name: "demo",
        last_name: "user",
        email: "demo@user.com",
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    EventForm: ["Event description cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```
```js
{
  entities: {
    events: {
      1: {
        id: 1,
        eventDate: "Mon Jun 02 12:02:39 -0700 2018",
        creatorId: 1
        location: "San Francisco",
        title: "Cool SF Party",
        description: "Really fun party with cool people",
        categoryId: 1
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "demo",
        lastName: "user",
        email: "demo@user.com",
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        eventId: 1,
      }
    },
    tickets: {
      1: {
        id: 1,
        purchaserId: 1,
        eventId: 1,
        quantity: 2,
        price: 10.00
      }
    },
    category: {
      1: {
        id: 1,
        name: "Food and drink",
        description: "Savor the flavor"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["email can't be blank", "first name can't be blank", "last name can't be blank"],
    eventForm: ["Location is required", "title is required"],
  },
  session: { currentUserId: 1 }
}
```

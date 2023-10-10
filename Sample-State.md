```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "GFam@gmail.com",
        username: "Dylan Q",
        reviews: ["1", "2"],
        reviewsBusinesses: ["1", "2"]
      },
      2: {
        id: 2,
        username: "Mike M",
        email: "mm@aa.io",
        reviews: ["3", "4"],
        reviewsBusinesses: ["1", "2"]
      },
      3: {
        id: 3,
        username: "Abbey H",
        email: "ah@aa.io",
        reviews: [],
        reviewsBusinesses: []
      }
    },
    business: {
      1: {
        id: 11,
        name: "Pizza Pizza",
        city: "San Francisco",
        state: "CA",
        zip: "95111",
        priceRange: "20-30",
        category: "Pizza",
        phoneNumber: "111-222-3333",
        reviews: ["1", "3"]
      },
      2: {
        id: 2,
        name: "Cookie Cakes",
        city: "San Francisco",
        state: "CA",
        zipCode: "12345",
        phoneNumber: "408-228-7080",
        priceRange: "60-100",
        category: "Dessert",
        reviews: ["2", "4"],
        reviewers: ["1", "2"],
        reviewRating: 2.5
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "AMAZING PIZZA",
        rating: "5",
        businessId: "1",
        userId: "1"
      },
      2: {
        id: 2,
        body: "Great food for the price",
        rating: "4",
        businessId: "2",
        userId: "1"
      },
      3: {
        id: 3,
        body: "It was okay",
        rating: "3",
        businessId: "1",
        userId: "2"
      },
      4: {
        id: 4,
        body: "Yuck",
        rating: "1",
        businessId: "2",
        userId: "2"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    commentForm: ["Comment can't be empty"]
  },
  session: { currentUserId: 1 }
}
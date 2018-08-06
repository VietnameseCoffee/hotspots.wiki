{
  entities: {
    reviews: {
      1: {
        id: 1,
        businessId: 1,
        text: "yum",
        author_id: 1,
        stars: 3,
        post_date: 11111
        imageIds: []
      },
      2: {
        id: 2,
        businessId: 1,
        text: "yummy",
        author_id: 2
        stars: 5,
        post_date: 11111
        imageIds: [1]
      },
    },
    images:
      businesses: {
        1: {
            id: 1,
            businessId: 1,
            reviewId: 2,
            imageUrl: "lol"
          },
      },
      profiles: {
        1: {
          userID: 2,
          imageUrl: "loool"
        },
      },
    },
    business: {
      1: {
        id: 1,
        name: "Wildflower Cafe",
        address: "11 Sansome",
        city: "San Francisco",
        latitude: 100.0,
        longitude: 100.0,
        stars: 4.0,
        price: 1,
        reviewIds: [1, 2],
        categoryIds: [1]
        hoursId: 1
      },
    },
    categories: {
      1: {
        businessId: 1,
        category: 'Salad',
      }
    },
    hours: {
      1: {
        businessId: 1,
        hours: '9-5, 9, 9, 9, 9, nil, nil',
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "Bob",
        lastName: "Dylan",
        reviewIds: [1],
        city: "San Francisco",
        state: "CA",
        profileImgUrl: [2]
      },
      2: {
        id: 2,
        firstName: "Jaylen",
        lastName: "Brown",
        reviewIds: [2],
        city: "San Francisco",
        state: "CA",
        profileImgUrl: [] // default
      },
    }
  },
  ui: {
    loading: true //bluebird
  },
  errors: {
    login: ["Incorrect username or password"],
  },
  session: {
    currentUserId: 3
  }
}

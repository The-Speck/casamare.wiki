```javascript
{
  entities: {
    houses: {
      1: {
        id: 1,
        address: "1600 Pennsylvania Ave NW, Washington, DC 20500",
        latitude: 38.8976763,
        longitude: -77.0365298,
        beds: 20,
        baths: 15,
        price: 1,
        sale: true,
        author_id: 11
      },
      2: {
        id: 2,
        address: "22 W 38th St, New York, NY 10018",
        latitude: 40.7513597,
        longitude: -73.9839223,
        beds: 1,
        baths: 1,
        price: 28000,
        sale: false,
        author_id: 25
      }
    },
    saves: {
      1: {
        id: 1,
        house_id: 2,
        user_id: 11
      },
      2: {
        id: 2,
        house_id: 1,
        user_id: 11
      }
    },
    users: {
      11: {
        id: 11,
        email: "alex@gmail.com",
      },
      25: {
        id: 25,
        username: "alice@yahoo.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    houseForm: ["House information cannot be blank"],
    search: ["address is out of bounds or doesn't exist"]
  },
  session: { currentUserId: 11 }
}
```
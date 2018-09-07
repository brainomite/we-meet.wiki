# Sample State

```js
{
  entities: {
    hometowns: {
      71: {
        id: 71,
        hometown: "Bronx Zoo, USA",
      },
      4: {
        id: 4,
        hometown: "Rio de Janeiro, Brazil",
      }
    },
    users: {
      19: {
        id: 19,
        email: "blue_macaw@fakemail.fake",
        imgUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        name: "Blue Macaw",
        hometownId: 4
      },
      2: {
        id: 2,
        email: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        name: "Blue Toucan",
        hometownId: 71
      }
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 19 }
}
```

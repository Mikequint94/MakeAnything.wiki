# Sample State

###INCOMPLETE

```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        img_url: "https://c1.staticflickr.com/8/7018/6478568647_7baefc8037_b.jpg",
        body: "Wooden Skeeball Game",
        author_id: 11,
        description: "From just a few simple household materials you can create this wonderful classic family-fun game",
        video_url: "https://www.youtube.com/watch?v=3XE17wYVos8"
      },
      2: {
        id: 2,
        img_url: "https://upload.wikimedia.org/wikipedia/commons/e/e4/Ingwer-W%C3%BCrfel.jpg",
        body: "How to make Candied Ginger from scratch",
        author_id: 25,
        description: "All you need is ginger, sugar, and water!"
      },
      3: {
        id: 3,
        img_url: "https://upload.wikimedia.org/wikipedia/commons/e/e4/Ingwer-W%C3%BCrfel.jpg",
        body: "Remote Controlled Phone Charger",
        author_id: 8,
        description: "This robot is easy to build and will make sure your phone is always charged",
        video_url: "https://www.youtube.com/watch?v=X-AjhXhk19U"
      }
    },
    steps: {
      63: {
        id: 63,
        title: "Acquire Resources",
        description: "You will need 3 eggs, 2 hammers, 5 rulers, and 1 green pillowcase",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Soft-Pillow-Green-Decoration-Deco-Snuggle-1241878.jpg",
        project_id: 22,
      },
      68: {
        id: 68,
        title: "Final Step",
        description: "Combine the eggs with the pillowcase and then you are done!  Congrats!",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Egg-Hens-Egg-Geese-Eggs-Comparison-Gaenseei-Pitched-1268240.jpg",
        video_url: "https://www.youtube.com/watch?v=tBYGmHagPDE",
        project_id: 22,
      },
    }
    users: {
      15: {
        id: 15,
        username: "art_arthur",
        email: "xoxoArtxoxo@yahoo.com"
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "duct_tape_dude",
        email: "Ducttapeislyfe@aol.com"
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      42: {
        id: 42,
        username: "glue_toucan",
        email: "hotncold@gluey.net"
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
    comments: {
      4: {
         id: 4,
         user_id: 6,
         project_id: 18,
         body: "This project was so fun to make!  Thanks for posting :)"
      },
      8: {
         id: 8,
         user_id: 15,
         project_id: 16,
         body: "I couldn't figure out step 4, how did you stick the feathers into the hole?"
      }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectForm: ["Project title cannot be blank"],
    stepForm: ["Step title cannot be blank"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: {
    currentUser: {
      id: 57,
      username: "CraftyCathy",
      email: "Craftgirl123@gmail.com"
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}
```
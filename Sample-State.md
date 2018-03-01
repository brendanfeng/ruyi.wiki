```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: "Board Game Extravaganza!",
        description: "I love board games!",
        img_url: null,
        story: null,
        creator_id: 11,
        backers: 0,
        public: false
      },
      2: {
        id: 2,
        title: "Video Game Development",
        description: "Best eSport since Starcraft",
        img_url: null,
        story: null,
        creator_id: 13,
        backers: 45,
        public: true
      },
      3: {
        id: 3,
        title: "Better Knee Pad",
        description: "New Sports Technology",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        story: "Made from a new material from the African country of Wakanda, we bring you the greatest innovation since prescription goggles!",
        creator_id: 17,
        backers: 16,
        public: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "StanJobs",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      13: {
        id: 13,
        username: "BobGates",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      29: {
        id: 29,
        username: "LTomlinson",
        img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
      },
      34: {
        id: 34,
        username: "DarrenBuffet",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
    rewards: {
      1: {
        id: 1,
        title: "A hug",
        description: "For comfort",
        pledge_amount: 10,
        project_id: 3
      }
    },
    categories: {
     1: {
        id: 1,
        title: "Games",
        description: "For the avid player",
        supercategory_id: null
  },
  ui: {
    loading: true/false,
    modal: true/false,
    dropdown: ["User Settings"]
  },
  errors: {
    login: ["Incorrect username/password combination"],
    AddProjectForm: ["Project title cannot be blank", "Project description cannot be blank"],
  },
  session: {
    currentUser: {
      id: 29
    }
  }
}
```
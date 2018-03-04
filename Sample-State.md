```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: "Board Game Extravaganza!",
        blurb: "I love board games!",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        story: "Going to build the largest library for board games in the heart of New York City!",
        category: "games",
        creator_id: 11,
        backers: 0,
        public: false
      },
      2: {
        id: 2,
        title: "Video Game Development",
        blurb: "Best eSport since Starcraft",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        story: "We're a games company producing a game specifically for competitive play that combines multiple genres - this is a ThirdPerson-Shooter RealTimeStrategy MOBA that will dominate the world!",
        category: "games",
        creator_id: 13,
        backers: 45,
        public: true
      },
      3: {
        id: 3,
        title: "Better Knee Pad",
        blurb: "New Sports Technology",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        story: "Made from a new material from the African country of Wakanda, we bring you the greatest innovation since prescription goggles!",
        category: "design & tech",
        creator_id: 17,
        backers: 16,
        public: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "StanJobs",
        email: "Occupations@apples.com",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      13: {
        id: 13,
        username: "BobGates",
        email: "fences@micro.com",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      34: {
        id: 34,
        username: "DarrenBuffet",
        email: "ayce@burkshire.com",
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
  ui: {
    loading: true/false,
    modal: true/false,
    dropdown: ["User Settings"]
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Password length is too short (minimum 6 characters)"]
    project_form: ["Please complete required fields"],
  },
  session: {
    currentUser: {
      id: 29,
      username: "LTomlinson",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}
```
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dankmemes",
        email: "myreactionwhen@gmail.com",
      },
      2: {
        id: 2,
        username: "viewtuber",
        email: "onecoolboi@gmail.com",
      },
    },
    channels: {
      2: {
        id: 2,
        author_id: 2,
        name: "viewvlogs",
      },
      5: {
        id: 5,
        author_id: 2,
        name: "shoechannel",
      },
    },
    videos: {
      2: {
        id: 2,
        title: "generic cat video",
        description: "Here is my cute cate. Don't get confused. He is the goat, but he ain't a goat.",
        author_id: 2,
      },
      16: {
        id: 16,
        title: "My mom says I need to make friends"
        description: "but I'm a rebel my guy lmao",
        author_id: 3,
      }
    },
    comments: {
      7: {
        id: 7,
        body: "this literally cured my low self esteem. Thanks TheAlphaiestOfMales834!",
        author_id: 1,
        video_id: 19,
      },
      9: {
        id: 9,
        body: "wow so relatable!",
        author_id: 3,
        video_id: 78,
      },
    },
    likes: {
      4: {
    	  id: 4,
    	  author_id: 2,
    	  video_id: 1,
      },
      6: {
        id: 6,
        user_id: 7,
        video_id: 8,
      },
    },
    dislikes: {
      1: {
    	  id: 1,
    	  user_id: 2,
        video_id: 3,
      },
      4: {
        id: 4,
        user_id: 5,
        video_id: 6,
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    videos: ["This video is not available."]
  },
  session: { id: 6 }
}
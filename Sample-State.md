{

  entities: {

    users: {

      34: {

        id: 37,

        username: "carmelaS58",

        email: "carmsoprano85@gmail.com"

      },

      61: {

        id: 46,

        username: "tsoprano55",

        email: "gabagool@aol.com"

      }

    },

    boards: {

      1: {

        id: 52,

        username: "artieB22",

        userId: 41,

        description: "fine Italian cuisine"

      },

      42: {

        id: 96,

        username: "bigbobby27",

        userId: 96,

        description: "train sets"

      }

    },

   pins {

      27: {

        id: 27,

        description: "calamari arrabbiata"

      },

      84: {

        id: 84,

        description: "vintage train set"

      },

      73: {

        id: 73,

        genre: "Rome Colosseum"

      }

    },

    pins_on_board: {

      98: {

        id: 98,

        boardId: 7,

        pinId: 11

      }

      35: {

        id: 35,

        boardId: 10,

        pinId: 14

      }

    }

  },

  session: {

    currentUser: 34

  },

  ui: {

    loading: true/false,

  },

  errors: {

    sessionErrors: ["Please enter a valid email address."]

  }

}
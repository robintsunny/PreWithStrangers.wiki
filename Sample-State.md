```JS
{

  entities: {
    users: {
      1: {
        id: 1,
        username: "RobinTSunny",
        hometown_id: 1,
      },
      2: {
        id: 2,
        username: "SethRollins",
        hometown_id: 4,
      },
      3: {
        id: 3,
        username: "AleisterBlack",
        hometown_id: 6,
      },
      4: {
        id: 4,
        username: "SamoaJoe",
        hometown_id: 6,
      },
    },
    
    cities: {
      1: {
        id: 1,
        name: "Dallas, TX"
      },
      4: {
        id: 4,
        name: "Huntington Beach, CA"
      },
      6: {
        id: 6,
        name: "Davenport, IA"
      },
      9: {
        id: 9,
        name: "Amsterdam, Holland"
      },
    },  
    
    events: {
      11: {
        id: 11,
        name: "King Slaying",
        description: "Bite the hand the feeds you"
        date: "23-05-2018",
        time: "1800",
        address: "123 Blackout Dr",
        city_id: 6,
        host_id: 2
      }, 
      22: {
        id: 22,
        name: "Nap Time",
        description: "How to put your opponents to sleep"
        date: "28-12-2020",
        time: "1200",
        address: "456 Coquina Clutch Court",
        city_id: 4,
        host_id: 4
      },
      44: {
        id: 44,
        name: "Defense with the Dark Arts",
        description: "No one can prepare for this"
        date: "28-02-2019",
        time: "0500",
        address: "789 Black Mass Ave",
        city_id: 9,
        host_id: 3
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Fields cannot be blank"],
  },

  session: { id: 57 }
}
```JS
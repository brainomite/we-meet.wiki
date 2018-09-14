# Sample State

```js
{
  entities: {
    hometowns: {
      4: {
        id: 4,
        hometown: "Albuquerque, New Mexico",
      }
    },
    users: {
      19: {
        id: 19,
        name: "Walter White",
        hometownId: 4
        groupIds: [1, 4, 17, 25]
      },
      2: {
        id: 2,
        name: "Gus Fring",
      }
      37: {
        id: 37,
        name: "Saul Goodman",
      }
    }
    groups: {
      1: {
        id: 1,
        name: "Albuquerque's Breaking Bad Fan club",
        description: "Calling for all fans who \"Breaking Bad\".\n We will have discussions on various episodes.\n Think you know \"Breaking Bad?\" Join us for our trivia nights!",
        hometownId: 4
      },
      4: {
        id: 4,
        name: "Chemistry Teachers who board game",
        description: "Calling for all chemistry teachers who have a passion for board gaming.\n We will have discussions on various tricks our trade can bring to the gaming world.\n You don't need to be currently teaching just have had taught chemistry at least once!",
        hometownId: 4
      },
      17: {
        id: 17,
        name: "Meth cooks united",
        description: "Calling for all methcooks and aspiring cooks passion for cooking meth.\n We will all learn from the great Heinsenberg.\n You don't need to be currently cooking just have had have cooked at least once!",
        hometownId: 4
      },
      25: {
        id: 25,
        name: "J. P. Wynne High School Parent association",
        description: "Calling for parents of students attending J. P. Wynne High School.\n We will discuss all the ways we can make J. P. Wynne High School a better place.\n Please only join if you have a child or are an adult sibling of a student attending J. P. Wynne High School.",
        hometownId: 4
      }
    },
    memberTypes: {
      1: {
        id: 1,
        type: "Organizer"
      },
      2: {
        id: 2,
        type: "Co-Organizer"
      },
      3: {
        id: 3,
        type: "Normal Member"
      }
    },
    groupMemberTypes: {
      1: {
        id: 1,
        groupId: 1,
        memberId: 19,
        memberTypeID: 3
      },
      2: {
        id: 2,
        groupId: 1,
        memberId: 2,
        memberTypeID: 3
      },
      3: {
        id: 3,
        groupId: 1,
        memberId: 37,
        memberTypeID: 1
      },      
    },
    countries: {
      1: {
        id: 1,
        countryName: "USA"
      }
    },
    venues: {
      26: {
        id: 26,
        name: "Randal Clark's Bar",
        address: "2933 Byrd Lane",
        address2: "",
        city: "Albuquerque",
        zip: "87102",
        countryId: 1
      }
    },
    events: {
      87: {
        id: 87,
        groupId: 1,
        title: "Lets re-watch episode 101!",
        description: "Lets re-watch episode 1 while eating chinese.\nAfterwards lets disect this thing!",
        maxAttendees: null,
        // Stored as a Date object
        startAt: "Sun Sep 16 2018 22:00:00 GMT-0400 (Eastern Daylight Time)",
        // Stored as a Date object
        endAt: "Mon Sep 17 2018 01:00:00 GMT-0400 (Eastern Daylight Time)",
        attendeeIds: [2, 19],
        hostIds: [2, 37]
      }
    },
    eventUsers: {
      117: {
        id: 117,
        eventId: 87,
        userId: 2,
        isHost: true,
        attending: true
      },
      623: {
        id: 623,
        eventId: 87,
        userId: 37,
        isHost: true,
        attending: false // a host in absentia
      },
      304: {
        id: 304,
        eventId: 87,
        userId: 19,
        isHost: false,
        attending: true
      },
    }
  },
  errors: {
    session: ["Incorrect username/password combination"],
    user: ["Email is a required field"],
  },
  ui: {
    loading: true/false,
    isUserNavMenuOpen: true/false,
  },
  session: { currentUserId: 19 }
}
```

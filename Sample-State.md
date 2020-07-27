```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "",
      },
      2: {
        id: 2,
        username: "",
      },
      3: {
        id: 3,
        username: "",
      }
    },
    servers: {
      1: {
        id: 1,
        title: "",
      },
      2: {
        id: 2,
        title: "",
      }
    },
    channels: {
      1: {
        id: 1,
        title: "",
        server_id: 1
      },
      2: {
        id: 1,
        title: "",
        server_id: 2
      },
      3: {
        id: 1,
        title: "",
        server_id: 1
      }
    },
    messages: {
      1: {
        id: 1,
        body: "",
        server_id: 2,
        channel_id: 1
      },
      2: {
        id: 2,
        body: "",
        server_id: 2,
        channel_id: 2
      },
      3: {
        id: 3,
        body: "",
        server_id: 1,
        channel_id: 1
      }
    },
}
```js

{
    entities: {
        users: {
            userId: User
        },

        messages: {
            messageId: Message
        },

        memberships: {
            memebershipId: Membership
        },

        servers: {
            serverId: Server
        },
        
        channels: {
            channelId: Channel
        },

    },

    ui: {
        modal: [false, 'userProfile', 'serverSettings', 'channelSettings', 'createServer', 'createChannel'],
        loading: [true/false],
        centerPanel: ['friends', 'channel'],
    },

    session: {
        sessionToken: 'string',
        user: userId
    },

    errors: {
        login: ["Login or password is invalid."],
        createUser: ["Username can't be blank"],
        createServer: ["Server name can't be blank"]
    }
}

```
This plugin joins a [Campfire](https://campfirenow.com/) room and sends a user-defined message, for example a "Build Succeeded" message.

### Configuration Options:

* **message** - Required - The message to send to the room.

### Build Settings

* **campfire** - All child properties are required.
    * **url** - Your Campfire chat room URL.
    * **authToken** - Your Campfire user authentication token.
    * **roomId** - Your Campfire room ID number.
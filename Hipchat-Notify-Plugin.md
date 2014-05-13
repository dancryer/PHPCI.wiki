This plugin joins a [HipChat](https://www.hipchat.com/) room and sends a user-defined message, for example a "Build Succeeded" message.

**Configuration Options:**

* `authToken` - Required - Your HipChat API authentication token (v1)
* `room` - Required - Your Hipchat room name or ID number. This can also be an array of room names or numbers, and the message will be sent to all rooms.
* `message` - Optional - The message to send to the room.

The default message is "%PROJECT_TITLE% built at %BUILD_URI%", but you will probably want to customise this.
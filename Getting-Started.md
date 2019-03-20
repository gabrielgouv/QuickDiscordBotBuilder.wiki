![Getting Started Header](https://i.imgur.com/blbPysE.png)

These instructions will guide you to create a new Bot for Discord. 

### Prerequisites
- An environment configured for Node.js. [Click here to install](https://nodejs.org/en/).
- A Bot Application registered in Discord Developer Portal. [Click here](https://github.com/gabrielgouv/QuickDiscordBotBuilder/wiki/Registering-a-Discord-Bot-in-Developer-Portal) to learn how to register a Bot.
- FFmpeg installed in your machine (Required only for playing audio). [Click here to download](https://www.ffmpeg.org/download.html).

### Building Our First Bot
Since your environment is already configured for Node.js, let's first install the QDBB module:

```bash
npm install qdbb
```

Let's create our Bot in TypeScript, this is quite simple:
```typescript
import { DiscordBot } from "qdbb";

const bot = new DiscordBot('BOT_TOKEN'); // Replace with your Bot token
```

**Token:** To get your Bot token go to [Discord Developer Portal](https://discordapp.com/developers/applications/) and than [select your Bot Application -> Settings -> Bot](https://i.imgur.com/HDRgM6t.png)

Now we can call start function from our Bot:
```typescript
bot.start();
```

When we compile and run our code we will receive a message like this on the console:

```
Started My First Bot with 0 command(s) loaded and 0 skipped.
```
Thats's okay, that means our Bot is already online but no command was added. Now let's write our first command...

### Adding New Commands

To create a command is pretty simple:

```typescript
const sayMyName: Command = {
    trigger: '!saymyname',
    description: '— Heisenberg',
    onTriggered: (action, args) => {
        const messageAuthor = action.getAuthor();
        action.reply(`Hello, ${messageAuthor}`)
    }
}
```

**- Trigger:** The name says it all. When a message is typed in the Discord chat with the trigger our command function is called (onTriggered).<br>
**- Description:** The description is not required, but it can be useful if you create a help command.<br>
**- onTriggered:** This is the function that will be called when the command is triggered. This function takes two arguments: BotAction (action) and an array of strings (args, arguments). An action can provide you a way to send a response to the user or get information about who activated the command. Arguments are all words that come after the trigger in the chat message.

**Note:** This Bot uses the default message processor: *Standard Message Processor*. To learn about message processors [click here](https://github.com/gabrielgouv/QuickDiscordBotBuilder/wiki/Message-Processor).

Next step is add the command in your Bot:

```typescript
bot.addCommand(sayMyName);
```

Now when we compile and run our Bot we got this on the console:
```
[ ADDED ] Added '!saymyname' command in commands list.
Started My First Bot with 1 command(s) loaded and 0 skipped.
```

[**Click here to view full code.**](https://github.com/gabrielgouv/QuickDiscordBotBuilder/blob/master/examples/getting-started.ts)
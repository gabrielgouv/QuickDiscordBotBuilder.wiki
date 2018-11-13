![Getting Started Header](https://i.imgur.com/blbPysE.png)

These instructions will guide you to create a new Bot for Discord. 

### Prerequisites
- An environment configured for NodeJS.
- A Bot Application registered in Discord Developer Portal. [Click here](https://github.com/gabrielgouv/QuickDiscordBotBuilder/wiki/Registering-a-Discord-Bot-in-Developer-Portal) to learn how to register a Bot.
- FFmpeg installed in your machine (Required only for playing audio)

### Building Our First Bot
Since your environment is already configured for NodeJS, let's first install the QDBB module:

```bash
npm install qdbb
```

Let's create our Bot in TypeScript, this is quite simple:
```typescript
import { DiscordBot } from "dqbb";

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

WIP
## templates
### basic command template
the actual bot template came with a /ping command out of the box:  
```
import { SlashCommandBuilder, Client, CommandInteraction } from "discord.js";

export const data = new SlashCommandBuilder()
  .setName("ping")
  .setDescription("Replies with Pong!");

export async function execute(
  client: Client,
  interaction: CommandInteraction
) {
  await interaction.reply("Pong!");
}
```
mine improved it only a tiny bit, just adding the ms delay count. still, my version is what I paste into new files when making new commands.
### template X.1
here's what I probably _should_ be pasting (used in more involved tasks like /suggest and /update):
```
import { SlashCommandBuilder, Client, GuildMember, ChatInputCommandInteraction } from "discord.js";
import { EmbedBuilder } from "discord.js";
import * as fs from "fs";
import * as path from "path";

const configPath = path.join(__dirname, "../../../config.json");

export const data = new SlashCommandBuilder()
  .setName("example")
  .setDescription("example desc")
export async function execute(
  client: Client,
  interaction: ChatInputCommandInteraction
) {
  // Load config
  const config = JSON.parse(fs.readFileSync(configPath, "utf-8"));
  const serverConfig = config.servers[interaction.guild.id];
  const member = interaction.member as GuildMember;

  await interaction.reply({
    content: "   "
    ephemeral: true
  })
}
```
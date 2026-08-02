# How to setup Discord Webhooks & GBG Alarms
## Create a webhook in Discord to use with Forge Hammer
Select the channel you want to get the messages sent to and click on the settings icon:

<img src="https://github.com/user-attachments/assets/7b3f08ba-71a4-4a6d-9f03-2d3d8eb75a34" />

In the window that opens you get a menu to the left, where you select integrations and the then showing webhook menu item to the right.
<img src="https://github.com/user-attachments/assets/02e1ffe2-4205-4f5a-812c-fafb1ac07693" />

Then select "New Webhook", choose a name for it and copy the Webhook Url.

<img src="https://github.com/user-attachments/assets/bbc0af36-9bdb-4fb6-82eb-38fe00be568a" />

You can also define a custom image for the Webhook.

## Configuration in Forge Hammer

In Forge of Empires select Forge Hammers menu button for Discord: If you don't see it you have to select it to be visible in the menu configuration.

<img src="https://github.com/user-attachments/assets/bb114ed4-e5ca-421e-95a1-a0b361d35b2e" />

In the Discord window you define a name for your hook, paste the Webhook Url, and click save.
Now the connection is established. In this window you can also create your own templates for messages you want to send.

<img alt="Bildschirmfoto 2026-07-18 um 07 54 26" src="https://github.com/user-attachments/assets/d688b4e3-7752-4e3b-b800-8059ad3f7720" />

Here you can create your custom messages. Available placeholders are listed. ":robot:" ist the code for showing the robot emoji in discord.
There are also further customizations that Discord provides:

You can use some [Markdown](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline).

Pinging custom groups or users can be achieved by their ID. To be able to see IDs, enable **developer mode** in your Discord settings.
- User ping syntax: `<@303034383893938393>`
- Group ping syntax: `<@&3434373535323434323>`
- [For timestamp syntax look here](https://discordtimestamp.org/)

In the GBG list on the map, you can select nor what your custom message is and what webhook to use:

<img src="https://github.com/user-attachments/assets/d462ddc2-ac81-4d7f-85e0-ab09a29fad1f" />

## Sending messages from the GBG window
Open the GBG map and the upcomming GBG battles popup, a soon as you select lines you will see the icon for Discord showing top right.

<img src="https://github.com/user-attachments/assets/1d4a9715-30cd-4f35-88f3-e9e4ef9d25fc" />

You can use either self created templates (dark icon) or the predefied one (brown icon). AS soon as you click the message gets send to your defined Discord Channel.

<img src="https://github.com/user-attachments/assets/ae2257a1-b971-4c57-b378-de6ee9009078" />

The minutes will count down as time passes and always show the correct time until opening.

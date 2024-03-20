# Alerts
> This page needs a refresh for clarity and updates. 
The individual parts are generally still good though.
## Overview
Alerts are some of the most powerful tools in PK Radar because map data is updated so frequently.<br>
The Discord app will raise a notification immediately after the trigger condition is met.<br>

> **Simply put -** Tell the bot _What_ and _Where_. Then it'll notify you ***When*** that happens.

Typically alerts are set for spawns but can include:
* Monsters
* Raids
* Quests
* Invasions
* Lures
* Gyms

<img src="https://user-images.githubusercontent.com/41926716/207770345-65e97b78-cd91-4d65-903f-b8b023c73429.JPEG" alt="100iv-notification" width="250"/><br>
e.g. An alert that triggers on 100iv in RDU shown on a home screen.

## Alert Anatomy
Alerts can appear anywhere Discord can: Lock Screen, Notification Center, and Banners.

The amount of info shown depends on the notification type. The first two types usually have several lines, but banners are shorter.<br>
<img src="https://user-images.githubusercontent.com/41926716/207772545-9ef94bcf-1b38-43c7-87b1-c2e005c2f840.JPEG" alt="squirtle-notification" width="250"/><br>

## Types

### Channel
Channel alerts are preconfigured by admins for popular choices to get players up and running quickly. Common channels are for 100% IVs, big magikarp, unowns, etc.<br>
Simply turn on notifications for that channel.<br>

<img src="https://user-images.githubusercontent.com/41926716/202067323-d48ad43d-aa90-4eba-8751-30836677e0a5.PNG" alt="big-fish-notification" width="250"/><br>

<details><summary>Big magikarp example</summary>
<p>

1. _Scroll_ through the PK Radar text channels to find `#rdu-big-fish`.<br>
<img src="https://user-images.githubusercontent.com/41926716/202063046-e13fe7bf-161e-4dff-9017-1893189f4a30.PNG" alt="channel-scroll" width="250"/><br><br>
1.  _Long press_ or _Right click_ `#rdu-big-fish`.<br>
<img src="https://user-images.githubusercontent.com/41926716/202062292-3ebe7b2e-64f9-4198-90fa-e0e21c7928c8.PNG" alt="big-fish-channel" width="250"/><br><br>
1. _Select_ `Notification Settings`<br>
<img src="https://user-images.githubusercontent.com/41926716/202062448-5b110244-afb1-4ec4-86bc-c4a38ee9cb6b.PNG" alt="notification settings" width="250"/><br><br>
1. _Select_ `All Notifications` then `Close`.<br>
<img src="https://user-images.githubusercontent.com/41926716/202063465-8ea7fa22-3f53-4988-8c23-e0e90e323137.PNG" alt="all-notifications" width="250"/><br><br>

The next magikarp found in RDU over 13.13kg will appear as an alert on devices logged into this Discord account.

> Some users have multiple Discord accounts. To avoid confusion make sure to **use the same login** for Discord Apps as the PK Radar web map.<br>
Ensure Notifications are enabled on your device for the Discord app.

> See also:<br>
[Discord's Channel Notification guide](https://support.discord.com/hc/en-us/articles/215253258-Notifications-Settings-101#h_570c11eb-b007-4e7c-8ae8-77515ea40c6a)<br>
[Alerts FAQ](./03-Alerts#FAQ)

</p>
</details>

### Custom
Also known as "DM alerts", these are user configured and sent to their individual account.

[<img src="https://user-images.githubusercontent.com/41926716/215292790-2232011b-0132-43da-a8c8-ea9e2f8b9306.png" alt="hundo" width="125"/>](#custom-alerts-access)

[<img src="https://user-images.githubusercontent.com/41926716/215293075-51d65f07-54ba-4f50-93f0-dd529a58886a.PNG" width="125"/>](#configuration)



## Custom Alerts Access
One of the most useful parts of a scanning system, this is a subscription feature to support operations, research & development.

See [Getting Started Guide](./01-Getting-Started#subscription-signup) or go straight to [patreon.com/pkradar](https://www.patreon.com/bePatron?u=40614053)<br>

[<img src="https://user-images.githubusercontent.com/41926716/215293492-d4dc01cd-7a9c-401b-81d2-e41b5ca2f499.png" width="250"/>](https://www.patreon.com/bePatron?u=40614053)

## Configuration
There are multiple ways to configure your custom alerts.<br>
Each method is just a different interface for the same alerts.
* [Built-in Web map](#Built-in-map)
* [Legacy Web](#Legacy-Alerts-Site)
* [Command Line Interface(CLI) or DMs](#command-line-interface-cli)

### Built-in map
The built-in web map interface is the main way to configure alerts.<br>
Review the [tutorial](./02-Web#built-in-tutorial) for instructions.
> We'll add docs, examples, and guides here as they're written.<br>

[<img src="https://user-images.githubusercontent.com/41926716/215294811-cb91006b-7e82-42e0-80d4-3d03e638d014.PNG" width="125"/>](./02-Web#built-in-tutorial)

[<img src="https://user-images.githubusercontent.com/41926716/215294150-f7ae6aa1-0b04-44d3-82c3-b9b30ee0afe1.PNG" width="125"/>](./02-Web#built-in-tutorial)

> Try the Legacy alerts site while learning the built-in config.

### Legacy Alerts site
For some [alerts.pkradar.com](https://alerts.pkradar.com) is more intuitive.
This can be helpful while learning the built-in interface.

[<img src="https://user-images.githubusercontent.com/41926716/215295145-d1c56b3c-e991-4d42-beda-8488aa728c00.PNG" width="250"/>](https://alerts.pkradar.com)

> This legacy interface will be phased out by its writers in the medium term.

### Command Line Interface (CLI)
The `CLI` is perhaps the best way for highly specific triggers and rapid bring-up.<br>
See the [poracle manual](https://muckelba.github.io/poracleWiki/userguide/en/options.html) for further info.

[<img src="https://user-images.githubusercontent.com/41926716/215295501-4bd9364b-f9ee-4f7a-8270-0ac3245524b0.PNG" width="250"/>](https://muckelba.github.io/poracleWiki/userguide/en/options.html)

## FAQ

#### I'm not getting DM notifications from the pk alerts bot, but I get other Discord notifications.

<details><summary>Allow messages from PK Radar server members like the alerts bot</summary>
<p>

Like any other social platform Discord has spam and unsolicited messages.<br>
To avoid this some will "block direct messages from server members" in `Privacy & Saftey` and forget it's been set.

Try this guide to allow messages from the PK Radar server so the PK Alerts bot can reach your account.<br>

[<img src="https://user-images.githubusercontent.com/41926716/214469881-a73760c5-c6ba-44b6-ac61-82ac34965d1e.jpg" alt="server member dm guide" width="500"/>](https://www.swipetips.com/how-to-block-messages-from-non-friends-on-discord)<br>

[Swipetips: How to block messages from non friend on Discord](https://www.swipetips.com/how-to-block-messages-from-non-friends-on-discord)<br>

</p>
</details>

### Discord help and links
[Discord Notifications 101](https://support.discord.com/hc/en-us/articles/215253258-Notifications-Settings-101)<br>

[Mobile App Notifications](https://support.discord.com/hc/en-us/articles/218892547--Mobile-Notifications-Settings-101)<br>

[How do I stop `@everyone` mentions from select servers?](https://support.discord.com/hc/en-us/articles/215253148-How-do-I-stop-everyone-mentions-from-select-servers-)

[How do I mute and disable notifications for specific channels?](https://support.discord.com/hc/en-us/articles/209791877-How-do-I-mute-and-disable-notifications-for-specific-channels-)
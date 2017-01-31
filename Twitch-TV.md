#Objective: 
Build a CodePen.io app that is functionally similar to this: https://codepen.io/FreeCodeCamp/full/Myvqmo/.


#Rules:
Don't look at the example project's code on CodePen. Figure it out for yourself.
You may use whichever libraries or APIs you need.
Reverse engineer the example project's functionality, and also feel free to persona
User Stories:

In software development and product management, a user story is a description consisting of one or more sentences in the everyday or business language of the end user or user of a system that captures what a user does or needs to do as part of his or her job function.

As a user, I can see whether Free Code Camp is currently streaming on Twitch.tv.
As a user, I can click the status output and be sent directly to the Free Code Camp's Twitch.tv channel.
As a user, if Free Code Camp is streaming, I can see additional details about what they are streaming.
As a user, I can search through the streams listed.
As a user, I will see a placeholder notification if a streamer has closed their Twitch account. You can verify this works by adding brunofin and comster404 to your array of Twitch streamers.

#Hints:

Here's an example call to Twitch.tv's JSON API: https://api.twitch.tv/kraken/streams/freecodecamp.
The relevant documentation about this API call is here: https://github.com/justintv/Twitch-API/blob/master/v3_resources/streams.md#get-streamschannel.
Here's an array of the Twitch.tv usernames of people who regularly stream coding: ["freecodecamp", "storbeck", "terakilobyte", "habathcx","RobotCaleb","thomasballinger","noobs2ninjas","beohoff"]


В качестве примера хорошо использовать: https://github.com/Rafase282/My-FreeCodeCamp-Code/wiki/Zipline-Use-the-Twitch.tv-JSON-API автор [Rafase282]

#urgent:
USAGE:
Replace the Twitch API base URL https://api.twitch.tv/kraken with https://wind-bow.gomix.me/twitch-api. Use this endpoint according to the Twitch API documentation.

NOTE:
This server caches data to lower the request rate. To prevent abuses this server accepts GET requests only, and serves only routes /users/:user, /channels/:channel, and /streams/:stream. These are more than enough to complete the challenge.


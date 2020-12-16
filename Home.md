Welcome to the BeatSaberSpotify wiki!

## Prerequisites
[.NET 4.7.2](https://dotnet.microsoft.com/download/dotnet-framework/net472)

[Python 3.8](https://www.python.org/downloads/)

[Beat Saber Song Loader](https://github.com/xyonico/BeatSaberSongLoader/releases)

[Playlist Loader](https://github.com/rithik-b/PlaylistLoaderPlugin/tree/master/PlaylistLoaderPlugin)

## Usage
Navigate to the root folder of your BeatSaber Install - you can use the ... button to find it

![image](https://user-images.githubusercontent.com/58376595/84227042-fae20200-ab15-11ea-8d40-578ba2e46d16.png)

Note that if you are a quest user, you can set this to anywhere on your computer - BeatSaberSpotify will automatically create a Songs and Playlist folder that you can use

Get the spotify URI from here:


![image](https://user-images.githubusercontent.com/58376595/84227298-9a06f980-ab16-11ea-9fb1-aff987b99df9.png)

The youtube URL can be obtained by copying and pasting the link

Username is your spotify or YouTube username

Headset Type is whatever headset you use

Version describes the model BeatSage uses to generate the tracks. Just now that v2 produces more interesting maps, whilst v2-flow produces more playable maps

Hit start when all fields are filled in


## Submitting an Issue
Please upload your log file (beatsaberspotify.log) alongside your report. This can be found next to the .exe file
Make sure to describe your issue in detail, and include any relevant URLs

## Building from Source

Go to https://developer.spotify.com/, and generate a client and secret id. Note these down. Information for generating an ID can be found [here](https://developer.spotify.com/documentation/web-api/quick-start/) (you only need to follow the first 3 steps)

Navigate to /gui, and open up the BeatSaberSpotify.sln. Navigate to the BackgroundWorker1_DoWork method

Find client_id and secret_id. Paste your client and secret id you generated earlier in their respective fields

Navigate to python_directory. Replace that with @"PATH/TO/PYTHON/SCRIPT", obviously replacing the path

Now you can begin developing!


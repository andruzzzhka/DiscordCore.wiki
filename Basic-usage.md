## Basic usage

**Creating a settings object**: 
```csharp
DiscordSettings settings = new DiscordSettings();

settings.modId = "SomeMod";            //Mod ID used in config
settings.modName = "Some cool mod";    //Mod name used in the UI
settings.modIcon = Sprites.modIcon;    //Mod icon (sprite)
settings.handleInvites = true;         //Indicates whether your mod will handle invites/spectator requests/join requests
settings.appId= 661577830919962645;    //App Client ID from the Discord Developer dashboard
```

**Creating an instance of the Discord client**:
```csharp
DiscordInstance discordInstance = DiscordManager.Instance.CreateInstance(settings);

//These events will only be called if the settings.handleInvites is set to true
discordInstance.OnActivityJoin += ActivityJoinHandler;
discordInstance.OnActivityJoinRequest += ActivityJoinRequestHandler;
discordInstance.OnActivityInvite += ActivityInviteHandler;
discordInstance.OnActivitySpectate += ActivitySpectateHandler;
```

**Example of activity (rich presence) update** (a better example can be found in the Discord Game SDK activity documentation):
```csharp
ActivityTimestamps timestamps = new ActivityTimestamps()
{
	Start = DateTimeOffset.UtcNow.ToUnixTimeSeconds(),
	End = DateTimeOffset.UtcNow.ToUnixTimeSeconds() + Mathf.RoundToInt(selectedSong.songDuration);
};

ActivityAssets assets = new ActivityAssets()
{
	LargeImage = "someImageAssetKey", 
	LargeText = "Pop-up when you hover over a large image",
	SmallImage = "someOtherImageAssetKey",
	SmallText = "Pop-up when you hover over a small image"
};

Discord.Activity activity = new Discord.Activity()
{
	State = "Playing the game",
	Details = "Some hard song",
	Timestamps = timestamps,
	Assets = assets,
	Instance = true,
};

discordInstance.UpdateActivity(activity);

```

More info about Discord Game SDK can be found here:<br/>
https://discordapp.com/developers/docs/game-sdk/activities

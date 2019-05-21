# Usage

### Show local notification

```csharp
var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "Test",
    Description = "Test Description",
    // if not specified, default sound will be played.
    Sound = Device.RuntimePlatform == Device.Android ?  "<file name without extension>" : "file name with extension", 
};
NotificationCenter.Current.Show(notification);
```

### Android

Add the sound file under Resources\raw (create raw folder if does not exist)

### iOS

Add the sound file under Resources.

[[https://github.com/thudugala/Plugin.LocalNotification/blob/master/Screenshots/SoundFileMap.png|alt=Sound file map]]

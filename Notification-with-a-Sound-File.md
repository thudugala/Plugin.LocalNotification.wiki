# Usage

### Show local notification

```csharp
var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "Test",
    Description = "Test Description",
    // if not specified, default sound will be played. In Android, this must be set in channel level. 
    Sound = Device.RuntimePlatform == Device.Android ?  "<file name without extension>" : "file name with extension", 
};
NotificationCenter.Current.Show(notification);
```

### Android

Add the sound file under Resources\raw (create raw folder if does not exist)

When Android >= 26, Sound must be set in Channel level. (After Version 4.0.0).

Create different Notification Channels with different names if you want to play different sound files.

```csharp
public class MainActivity : global::Xamarin.Forms.Platform.Android.FormsAppCompatActivity
{
	protected override void OnCreate(Bundle savedInstanceState)
	{
                .....
                // Must create a Notification Channel when API >= 26
                // you can created multiple Notification Channels with different names.
                NotificationCenter.CreateNotificationChannel(
                        new Plugin.LocalNotification.Platform.Droid.NotificationChannelRequest
                        {
                                Sound = Resource.Raw.<file name without extension>.ToString()
                        });
		.....	
                LoadApplication(new App());
		.....	
		NotificationCenter.NotifyNotificationTapped(Intent);
	}

	protected override void OnNewIntent(Intent intent)
	{
		NotificationCenter.NotifyNotificationTapped(intent);
		base.OnNewIntent(intent);
	}
}
```

### iOS

Add the sound file under Resources.

[[https://github.com/thudugala/Plugin.LocalNotification/blob/master/Screenshots/SoundFileMap.png|alt=Sound file map]]

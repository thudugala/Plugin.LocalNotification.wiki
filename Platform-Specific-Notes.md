### Android

Notification Icon must be set for notification to appear. 

You can set the notification Icon by setting the following property from inside your Android project:

```csharp
LocalNotificationService.NotificationIconId = Resource.Drawable.YOU_ICON_HERE
```

or

By adding icon.png to Resources\drawable

![](https://raw.githubusercontent.com/tmt242001/Plugin.LocalNotification/master/Screenshots/AndroidNotificationIcon.png)

#### Setup

To receive Local Notification tap event.
Include the following code in the OnNewIntent() method of MainActivity:

```csharp
public class MainActivity : global::Xamarin.Forms.Platform.Android.FormsAppCompatActivity
{
	protected override void OnNewIntent(Intent intent)
	{
		LocalNotificationService.NotifyNotificationTapped(intent);
		base.OnNewIntent(intent);
	}
}
```

### iOS

#### Setup

You must get permission from the user to allow the app to show local notifications.
Also, To receive Local Notification tap event.
Include the following code in the FinishedLaunching() method of AppDelegate:

```csharp
public partial class AppDelegate : global::Xamarin.Forms.Platform.iOS.FormsApplicationDelegate
{        
	public override bool FinishedLaunching(UIApplication app, NSDictionary options)
	{
		global::Xamarin.Forms.Forms.Init();

		LocalNotificationService.Init();

		LoadApplication(new App());
		
		.....
	}
}
```

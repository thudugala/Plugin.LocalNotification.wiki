# Setup

- `Plugin.LocalNotification` Available on NuGet: https://www.nuget.org/packages/Plugin.LocalNotification
- Install Version 10.0.0 above

## Platform Support

| Feature                       | net6.0-ios | net6.0-android |
| ----------------------------- | ----------- | --------------- |
| Required SDK                  | >= 10       | >= API 21       |
| Title                         | ✅          | ✅             |
| Description                   | ✅          | ✅             |
| Subtitle                      | ✅          | ✅             |
| Scheduled                     | ✅          | ✅             |
| Custom Sounds                 | ✅          | ✅             |
| Images                        | ✅          | ✅             |
| Notification Actions          | ✅          | ✅             |
| Clear Delivered Notifications | ✅          | ✅             |
| Get Pending Notifications     | ✅          | ✅             |
| Get Delivered Notifications   | ✅          | ✅             |

# Usage

### Setup 
```cs
public static MauiApp CreateMauiApp()
{
	var builder = MauiApp.CreateBuilder();
	builder
		.UseMauiApp<App>()
		.........
		.UseLocalNotification();
			
	return builder.Build();
}
```

### Show local notification

```csharp
var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "Test",
    Description = "Test Description",
    ReturningData = "Dummy data", // Returning data when tapped on notification.
    Schedule = 
    {
        NotifyTime = DateTime.Now.AddSeconds(30) // Used for Scheduling local notification, if not specified notification will show immediately.
    }
};
await LocalNotificationCenter.Current.Show(notification);
```

> #### Using MVVM
> You can use INotificationService without LocalNotificationCenter.Current as it is dependency injected

### Receive local notification tap event

```csharp
public partial class App : Application
{
	public App()
	{
		InitializeComponent();

		// Local Notification tap event listener
		LocalNotificationCenter.Current.NotificationActionTapped += OnNotificationActionTapped;

		MainPage = new MainPage();
	}
	
	private void OnNotificationActionTapped(NotificationEventArgs e)
    	{
           if (e.IsDismissed)
           {
               // your code goes here
               return;
           }
	   if (e.IsTapped)
           {
               // your code goes here
               return;
           }
           // if Notification Action are setup
           switch (e.ActionId)
           {
               // your code goes here
           }
	}
}
```
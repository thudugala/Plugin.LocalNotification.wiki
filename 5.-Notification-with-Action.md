_From version 7.0.0 and above_

### Register Categories with actions

Setup Categories at the beginning of the app

## .Net MAUI

```csharp
public static class MauiProgram
{
	public static MauiApp CreateMauiApp()
	{
		var builder = MauiApp.CreateBuilder();
		builder
			.UseMauiApp<App>()
                        ....
			.UseLocalNotification(config =>
			{
                        	config.AddCategory(new NotificationCategory(NotificationCategoryType.Status)
                        	{
                                	ActionList = new HashSet<NotificationAction>(new List<NotificationAction>()
                    			{
                        			new NotificationAction(100)
                        			{
                            				Title = "Hello",
                            				Android =
                            				{
                                				LaunchAppWhenTapped = true,
                                				IconName =
                                				{
                                    					ResourceName = "i2"
                                				}
                            				}
                        			},
                        			new NotificationAction(101)
                        			{
                            				Title = "Close",
                            				Android =
                            				{
                                				LaunchAppWhenTapped = false,
                                				IconName =
                                				{
                                    					ResourceName = "i3"
                                				}
                            				}
                        			}                                	
                    			})
                		});
			});
                return builder.Build();
	}
}
```

## Xamarin.Forms

```csharp
 LocalNotificationCenter.Current.RegisterCategoryList(new HashSet<NotificationCategory>(new List<NotificationCategory>()
            {
                new NotificationCategory(NotificationCategoryType.Status)
                {
                    ActionList = new HashSet<NotificationAction>( new List<NotificationAction>()
                    {
                        new NotificationAction(100)
                        {
                            Title = "Hello",
                            iOSAction = iOSActionType.None
                        },
                        new NotificationAction(101)
                        {
                            Title = "Close",
                            iOSAction = iOSActionType.None
                        }
                    })
                }
            }));
```

If Requesting Notification has CategoryType set to one of the Registered Category, the Notification will show the actions in that Category.

```csharp
var request = new NotificationRequest
{
   NotificationId = 100,
   Title = "Test",
   Description = "Test Description",               
   CategoryType = NotificationCategoryType.Status,                
};          
```

How to action on Notification action tap

```csharp
NotificationCenter.Current.NotificationActionTapped += Current_NotificationActionTapped;

private void Current_NotificationActionTapped(NotificationActionEventArgs e)
        {
            switch (e.ActionId)
            {
                case 100:
                    Device.BeginInvokeOnMainThread(() =>
                    {
                        DisplayAlert(e.Request.Title, "Hello Button was Tapped", "OK");
                    });
                    break;

                case 101:
                    NotificationCenter.Current.Cancel(e.Request.NotificationId);
                    break;
            }
        }
```

### Android 

[[https://github.com/thudugala/Plugin.LocalNotification/blob/master/Screenshots/AndroidNotificationAction.png|alt=Android Notification Action]]
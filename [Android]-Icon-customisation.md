You can change the notification icon by setting `NotificationRequest.Android.IconSmallName`

```cs
using Plugin.LocalNotification;
using Plugin.LocalNotification.Core.Models;

var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "Test",
    Description = "Test Description",
    Android =
    {
        IconSmallName =
        {
              ResourceName = "my_icon",
        }            
    }
};
await LocalNotificationCenter.Current.Show(notification);
```
## .Net MAUI

after that add "my_icon.png" to Resources/Images

![image](https://user-images.githubusercontent.com/4112014/182257903-dafd4192-b6f9-4388-b4a7-1d26e5606ebb.png)

## Xamarin.Forms

after that add "my_icon.png" to Android Project Resources/drawable

![image](https://user-images.githubusercontent.com/4112014/59819463-10e23a00-937c-11e9-86b6-4acf619b9ff1.png)

Set the small icon to use in the notification layouts. Different classes of devices may return in different sizes. See the UX guidelines for more information on how to design these icons.

### If Icon not displaying in the notification, a white square is shown instead

Please follow Google's Design Guidelines https://material.io/design/platform-guidance/android-notifications.html#behavior

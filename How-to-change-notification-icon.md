_From Version above version 4.0.0_

You can change notification icon by setting NotificationRequest.Android.IconName

```cs
var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "Test",
    Description = "Test Description",
    Android =
    {
        IconName = "my_icon.png"
    }
};
NotificationCenter.Current.Show(notification);
```

after that add "my_icon.png" to Android Project Resources/drawable

![image](https://user-images.githubusercontent.com/4112014/59819463-10e23a00-937c-11e9-86b6-4acf619b9ff1.png)

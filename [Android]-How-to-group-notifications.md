_From Version above version 5.0.1_

You can group notification by setting NotificationRequest.Android.Group and NotificationRequest.Android.IsGroupSummary

First you must create the Summary notification 

```cs
var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "Summary",
    Description = "Summary Description",
    Android =
    {
        Group = "example.GROUP_01",
        IsGroupSummary = true
    }
};
NotificationCenter.Current.Show(notification);
```

Then you can create child notification for the group

```cs
var notification = new NotificationRequest
{
    NotificationId = 200,
    Title = "Child 1",
    Description = "Child 1 Description",
    Android =
    {
        Group = "example.GROUP_01"
    }
};
NotificationCenter.Current.Show(notification);

var notification = new NotificationRequest
{
    NotificationId = 300,
    Title = "Child 2",
    Description = "Child 2 Description",
    Android =
    {
        Group = "example.GROUP_01"
    }
};
NotificationCenter.Current.Show(notification);
```

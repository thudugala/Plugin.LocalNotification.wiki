To repeat a notification, **notification must be Scheduled**. You can Schedule notification by setting `NotifyTime` in `NotificationRequest`.

There are 3 repeat patterns, you can specify one of them by setting `Repeats` in `NotificationRequest`
1. Daily (Notification should repeat next day at same time)
2. Weekly (Notification should repeat next week at same day, same time)
3. TimeInterval (Notification to be delivered after the specified amount of time elapses)

> if the pattern is TimeInterval you must set `NotifyRepeatInterval` in `NotificationRequest`

example 
```cs
var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "Test",
    Description = "Test Description",
    NotifyTime = DateTime.Now.AddHours(1),
    Repeats = NotificationRepeat.TimeInterval,
    NotifyRepeatInterval = TimeSpanExt.ToTimeSpanExt(TimeSpan.FromHours(4))
};
NotificationCenter.Current.Show(notification);
```
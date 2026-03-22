# Android Notification Channels Guide

## Overview

Starting with Android 8.0 (API level 26), all notifications must be assigned to a notification channel. Channels allow users to control how notifications appear and behave on their devices.

## Channel Features
- Group notifications by type
- Allow users to control notifications at a channel level
- Customize notification behavior per channel
- Support different importance levels
- Configure sound, vibration, and other settings per channel

## Setting Up Channels

### In .NET MAUI

```csharp
using Plugin.LocalNotification;
using Plugin.LocalNotification.Core.Models.AndroidOption;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .UseLocalNotification(config =>
            {
                config.AddAndroid(android =>
                {
                    // Default channel for general notifications
                    android.AddChannel(new AndroidNotificationChannelRequest
                    {
                        Id = "general_channel",
                        Name = "General",
                        Description = "General notifications",
                        Importance = AndroidImportance.Default
                    });

                    // High-priority channel for important alerts
                    android.AddChannel(new AndroidNotificationChannelRequest
                    {
                        Id = "urgent_channel",
                        Name = "Important Alerts",
                        Description = "Critical notifications that require immediate attention",
                        Importance = AndroidImportance.High,
                        EnableVibration = true,
                        EnableLights = true,
                        LightColor = new AndroidColor { ResourceName = "red" }
                    });

                    // Silent channel for background updates
                    android.AddChannel(new AndroidNotificationChannelRequest
                    {
                        Id = "silent_channel",
                        Name = "Silent Updates",
                        Description = "Background updates and non-urgent information",
                        Importance = AndroidImportance.Low,
                        EnableVibration = false,
                        EnableSound = false
                    });
                });
            });

        return builder.Build();
    }
}
```

### In Xamarin.Forms

```csharp
public class MainActivity : global::Xamarin.Forms.Platform.Android.FormsAppCompatActivity
{
    protected override void OnCreate(Bundle savedInstanceState)
    {
        base.OnCreate(savedInstanceState);

        // Create default notification channel
        LocalNotificationCenter.CreateNotificationChannel(
            new Plugin.LocalNotification.Platform.Droid.AndroidNotificationChannelRequest
            {
                Id = "general_channel",
                Name = "General",
                Description = "General notifications",
                Importance = AndroidImportance.Default
            });

        // Create high-priority channel
        LocalNotificationCenter.CreateNotificationChannel(
            new Plugin.LocalNotification.Platform.Droid.AndroidNotificationChannelRequest
            {
                Id = "urgent_channel",
                Name = "Important Alerts",
                Description = "Critical notifications",
                Importance = AndroidImportance.High,
                EnableVibration = true,
                EnableLights = true
            });

        LoadApplication(new App());
        LocalNotificationCenter.NotifyNotificationTapped(Intent);
    }

    protected override void OnNewIntent(Intent intent)
    {
        LocalNotificationCenter.NotifyNotificationTapped(intent);
        base.OnNewIntent(intent);
    }
}
```

## Using Notification Channels

### Basic Usage

```csharp
var notification = new NotificationRequest
{
    NotificationId = 100,
    Title = "New Message",
    Description = "You have a new message",
    Android =
    {
        ChannelId = "general_channel"
    }
};
await LocalNotificationCenter.Current.Show(notification);
```

### High-Priority Notification

```csharp
var urgentNotification = new NotificationRequest
{
    NotificationId = 101,
    Title = "⚠️ Important Alert",
    Description = "Critical system update required",
    Android =
    {
        ChannelId = "urgent_channel",
        Priority = AndroidPriority.High,
        TimeoutAfter = TimeSpan.FromHours(1)
    }
};
await LocalNotificationCenter.Current.Show(urgentNotification);
```

### Silent Notification

```csharp
var silentNotification = new NotificationRequest
{
    NotificationId = 102,
    Title = "Background Sync",
    Description = "Data synchronized successfully",
    Android =
    {
        ChannelId = "silent_channel",
        Priority = AndroidPriority.Low
    }
};
await LocalNotificationCenter.Current.Show(silentNotification);
```

## Channel Configuration Options

| Property | Description | Default |
|----------|-------------|---------|
| Id | Unique identifier for the channel | Required |
| Name | User-visible name of the channel | Required |
| Description | User-visible description | Optional |
| Importance | Notification priority level | Default |
| EnableLights | Whether to display notification lights | false |
| EnableVibration | Whether to vibrate | true |
| LightColor | Color of notification LED | null |
| EnableSound | Whether to play a sound | true |
| Sound | Custom sound for notifications | null |
| VibrationPattern | Custom vibration pattern | null |

## Best Practices

1. **Channel Planning**
   - Plan your channels before implementing
   - Group similar notifications together
   - Keep the number of channels manageable

2. **Channel Names**
   - Use clear, concise names
   - Make purpose obvious to users
   - Consider localization

3. **Importance Levels**
   - Use appropriate importance levels
   - Reserve high importance for urgent notifications
   - Consider user experience

4. **Channel Management**
   - Don't delete and recreate channels
   - Can't modify channel settings after creation
   - Users can modify channel settings

5. **Testing**
   - Test on different Android versions
   - Verify channel settings work as expected
   - Check user experience of channel settings

## Note on Android 13+

From Android 13 (API 33) onwards:
- Runtime permission required for notifications
- Use `POST_NOTIFICATIONS` permission
- Handle permission request appropriately

## Common Issues

1. **Notifications not showing**
   - Check channel importance level
   - Verify channel ID matches
   - Confirm notification permissions

2. **Sound/Vibration not working**
   - Check channel settings
   - Verify device not in DND mode
   - Confirm proper sound file format

3. **Channel settings not updating**
   - Cannot modify existing channels
   - Create new channel with different ID
   - Guide users to system settings



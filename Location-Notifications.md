# Location-Based Notifications Guide

## Overview

Location-based notifications (Geofencing) allow your app to trigger notifications when users enter or exit specified geographic areas.

## Requirements

- Install the **`Plugin.LocalNotification.Geofence`** NuGet package in addition to `Plugin.LocalNotification`
- Call `.UseLocalNotificationGeofence()` in your `MauiProgram.cs` after `.UseLocalNotification()`

```csharp
using Plugin.LocalNotification;
using Plugin.LocalNotification.Geofence;

builder
    .UseLocalNotification()
    .UseLocalNotificationGeofence(); // Required for geofence support
```

## Features
- Enter/Exit triggers
- Customizable radius
- Multiple geofence support
- Repeating geofence notifications
- Platform-specific optimizations

## Initial Setup

### 1. Platform Configuration

#### Android Setup

1. Add permissions to `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-feature android:name="android.hardware.location" android:required="false" />
<uses-feature android:name="android.hardware.location.gps" android:required="false" />
<uses-feature android:name="android.hardware.location.network" android:required="false" />
```
If your application is targeting Android 10 - Q (API Level 29 or higher) and is requesting LocationAlways, you must also add this permission request:

```XML
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

2. For Android 10+ (API level 29+), add in `MainActivity.cs`:

#### iOS Setup

1. Add keys to `Info.plist`:
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>This app needs access to location when open to provide location-based notifications.</string>
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>This app needs access to location when in the background for notifications.</string>
<key>UIBackgroundModes</key>
<array>
    <string>location</string>
    <string>fetch</string>
    <string>remote-notification</string>
</array>
```

2. Add to `PrivacyInfo.xcprivacy`:
```xml
<key>NSPrivacyCollectedDataTypes</key>
<array>
    <string>NSPrivacyCollectedDataTypePreciseLocation</string>
</array>
```

### 2. Permission Handling

Request necessary permissions at runtime:

```csharp
using Plugin.LocalNotification;
using Plugin.LocalNotification.Core.Models;
using Plugin.LocalNotification.Core.Models.AppleOption;

public async Task RequestLocationPermissions()
{
    try
    {
        // Check and request notification permissions
        if (!await LocalNotificationCenter.Current.AreNotificationsEnabled())
        {
            await LocalNotificationCenter.Current.RequestNotificationPermission(
                new NotificationPermission
                {
                    Apple = 
                    {
                        LocationAuthorization = AppleLocationAuthorization.Always // or WhenInUse
                    }
                });
        }

        // Request location permissions
        var status = await Permissions.RequestAsync<Permissions.LocationWhenInUse>();
        if (status != PermissionStatus.Granted)
        {
            // Handle permission denial
        }
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Permission request failed: {ex.Message}");
    }
}
```

## Implementation Examples

### 1. Basic Entry Notification

Triggers when the user enters the specified area:

```csharp
using Plugin.LocalNotification;
using Plugin.LocalNotification.Core.Models;

var entryNotification = new NotificationRequest
{
    NotificationId = 1001,
    Title = "Location Alert",
    Description = "You have entered the target area",
    Geofence = 
    {
        Center = 
        {
            Latitude = -37.003578276665095,
            Longitude = 174.78484574983338
        },
        RadiusInMeters = 100  // 100-meter radius
    }
};

await LocalNotificationCenter.Current.Show(entryNotification);
```

### 2. Entry and Exit Notifications

Monitor both entering and leaving an area:

```csharp
var boundaryNotification = new NotificationRequest
{
    NotificationId = 1002,
    Title = "Boundary Alert",
    Description = "Area boundary crossed",
    Geofence = 
    {
        Center = 
        {
            Latitude = -37.003578276665095,
            Longitude = 174.78484574983338
        },
        RadiusInMeters = 100,
        NotifyOn = NotificationRequestGeofence.GeofenceNotifyOn.OnEntry | 
                   NotificationRequestGeofence.GeofenceNotifyOn.OnExit
    }
};

await LocalNotificationCenter.Current.Show(boundaryNotification);
```

### 3. Repeating Geofence

Continuous location monitoring:

```csharp
var repeatingGeofence = new NotificationRequest
{
    NotificationId = 1003,
    Title = "Area Monitor",
    Description = "Location boundary activity detected",
    Geofence = 
    {
        Center = 
        {
            Latitude = -37.003578276665095,
            Longitude = 174.78484574983338
        },
        RadiusInMeters = 100,
        Apple = 
        {
            Repeats = true
        },
        Android = 
        {
            ExpirationDurationInMilliseconds = -1  // Never expire
        }
    }
};

await LocalNotificationCenter.Current.Show(repeatingGeofence);
```

## Best Practices

### 1. Battery Optimization

```csharp
public static class GeofenceSettings
{
    // Minimum radius to reduce battery drain
    public const int MinimumRadiusMeters = 100;
    
    // Maximum number of concurrent geofences
    public const int MaxGeofences = 20;
    
    // Minimum distance between geofences
    public const int MinDistanceBetweenFencesMeters = 200;
}
```

### 2. Error Handling

```csharp
public async Task SafeCreateGeofence(Location location)
{
    try
    {
        // Validate location
        if (!IsValidLocation(location))
            throw new ArgumentException("Invalid location coordinates");

        // Check existing geofences
        var pending = await LocalNotificationCenter.Current.GetPendingNotificationList();
        if (pending.Count >= GeofenceSettings.MaxGeofences)
        {
            // Remove oldest or handle limit
        }

        // Create geofence
        await CreateGeofenceNotification(location);
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Geofence creation failed: {ex.Message}");
        // Handle error appropriately
    }
}
```

## Platform-Specific Considerations

### Android
- Background location requires explicit user permission
- Battery optimisation may affect monitoring
- Location accuracy depends on device settings
- Consider implementing retry logic

### iOS
- Requires appropriate authorisation level
- Background app refresh affects monitoring
- More consistent behaviour than Android
- Consider power usage implications

## Troubleshooting

### Common Issues

1. **Notifications not triggering**
   - Verify location permissions
   - Check location services status
   - Confirm the geofence radius is appropriate
   - Review battery optimisation settings

2. **Delayed notifications**
   - Check background refresh settings
   - Verify network connectivity
   - Review location accuracy settings
   - Consider system power mode

3. **Battery drain**
   - Optimise geofence radius
   - Limit number of active geofences
   - Use appropriate monitoring intervals
   - Consider implementing batching

## Privacy and Security

### 1. User Privacy
- Clearly explain location usage
- Provide easy opt-out options
- Minimise data collection
- Follow privacy regulations

### 2. Security Considerations
- Secure location data storage
- Implement proper error handling
- Use appropriate authorisation levels
- Regular security audits

## Additional Resources

- [.NET MAUI Geolocation Documentation](https://learn.microsoft.com/en-us/dotnet/maui/platform-integration/device/geolocation)
- [iOS Location Services](https://developer.apple.com/documentation/corelocation)
- [Android Geofencing](https://developer.android.com/training/location/geofencing)

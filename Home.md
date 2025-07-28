# Plugin.LocalNotification

A comprehensive local notification plugin for .NET MAUI and Xamarin.Forms applications.

## Overview

This plugin provides a simple and flexible way to implement local notifications in your .NET MAUI and Xamarin.Forms applications. It supports both Android and iOS platforms with features like scheduled notifications, custom sounds, notification actions, and more.

## Installation

- Available on NuGet: [Plugin.LocalNotification](https://www.nuget.org/packages/Plugin.LocalNotification)

### For .NET MAUI Applications
- Install Version 10.0.0 or above
- Add the package to your project

### For Xamarin.Forms Applications (Support ended on May 1, 2024)
- Install into your platform-specific projects (iOS/Android)
- Install into any .NET Standard 2.0/2.1 projects required for your app
- Must use Xamarin.Forms 4.5.0.356 or above

## Features Matrix

| Feature                       | iOS | Android |
| ---------------------------- | --- | ------- |
| Required SDK                 | ≥ 10 | ≥ API 19 |
| Title                        | ✅ | ✅ |
| Description                  | ✅ | ✅ |
| Subtitle                     | ✅ | ✅ |
| Scheduled Notifications      | ✅ | ✅ |
| Custom Sounds               | ✅ | ✅ |
| Images                      | ✅ | ✅ |
| Notification Actions        | ✅ | ✅ |
| Clear Delivered Notifications | ✅ | ✅ |
| Get Pending Notifications   | ✅ | ✅ |
| Get Delivered Notifications | ✅ | ✅ |
| Location-Based Notifications | ✅ | ✅ |
| Notification Groups         | ✅ | ✅ |

## Documentation

### Getting Started
1. [.NET MAUI Usage Guide](./1.-Usage-10.0.0--.Net-MAUI)
2. [Xamarin.Forms Usage Guide](./2.-Usage-10.0.0-Xamarin.Forms-(Support-ended-on-May-1,-2024))

### Common Features
- [Scheduled Notifications](./3.-Scheduled-Android-notifications)
- [Repeat Notifications](./4.-Repeat-Notification)
- [Notification Actions](./5.-Notification-with-Action)
- [Location-Based Notifications](./Location-Notifications)
- [Custom Sound](./Notification-with-a-Sound-File)

### Platform-Specific Guides
- [Android Notification Channels](./[Android---=-26]-Notification-Channel)
- [Android Notification Icon](./[Android]-How-to-change-notification-icon)
- [Android Notification Groups](./[Android]-How-to-group-notifications)
- [iOS Push Notifications](./[iOS]-Working-with-push-notifications)

### Advanced Topics
- [Logging](./Logging)
- [JSON Serializer Configuration](./Switching-Json-Serializer)
- [Troubleshooting Guide](./Frequently-Asked-Questions)
- [Common Issues](./Unable-to-compile-Maui-app-when-TargetFrameworks-include-other-than-Android-and-iOS)

## Support

If you encounter any issues or have questions, please visit our [GitHub Issues](https://github.com/thudugala/Plugin.LocalNotification/issues) page.
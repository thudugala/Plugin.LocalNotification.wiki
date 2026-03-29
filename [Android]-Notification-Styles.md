# Android Notification Styles

Android supports several rich notification layouts beyond the default single-line text view. This plugin exposes these through the `AndroidOptions.Style` property on `NotificationRequest`.

Set `AndroidOptions.Style` to an instance of one of the style classes described below. Leave it `null` (the default) to keep the automatic behaviour: a **BigPicture** style is used when `NotificationRequest.Image` is set, otherwise a **BigText** style is used when `Description` is non-empty.

All style classes live in the `Plugin.LocalNotification.Core.Models.AndroidOption` namespace.

---

## Inbox Style

`AndroidInboxStyle` displays multiple short lines of text in the expanded notification view — ideal for email summaries, log feeds, or multi-item alerts.

```csharp
using Plugin.LocalNotification.Core.Models;
using Plugin.LocalNotification.Core.Models.AndroidOption;

var notification = new NotificationRequest
{
    NotificationId = 200,
    Title = "3 new messages",
    Description = "Alice, Bob, Carol",
    Android =
    {
        Style = new AndroidInboxStyle
        {
            ContentTitle = "3 new messages",  // optional – overrides Title in expanded view
            SummaryText = "alice@example.com",
            Lines =
            [
                "Alice: Hey, are you free later?",
                "Bob: Don't forget the meeting at 3pm",
                "Carol: Sent you the report"
            ]
        }
    }
};
await LocalNotificationCenter.Current.Show(notification);
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Lines` | `IList<string>` | Lines of text to show. Android renders up to ~5–7 lines. |
| `ContentTitle` | `string?` | Overrides the notification title in the expanded view. |
| `SummaryText` | `string?` | Footer text shown below the lines. |

---

## Messaging Style

`AndroidMessagingStyle` renders a conversation thread, with per-message sender names and timestamps. It is the recommended style for chat and messaging applications.

```csharp
using Plugin.LocalNotification.Core.Models;
using Plugin.LocalNotification.Core.Models.AndroidOption;

var me = new AndroidStylePerson { Name = "Me" };
var alice = new AndroidStylePerson { Name = "Alice", Key = "user_alice" };

var notification = new NotificationRequest
{
    NotificationId = 201,
    Title = "Team Chat",
    Android =
    {
        Style = new AndroidMessagingStyle
        {
            Person = me,
            ConversationTitle = "Team Chat",
            IsGroupConversation = true,
            Messages =
            [
                new AndroidStyleMessage
                {
                    Text = "Good morning everyone!",
                    Person = alice,
                    Timestamp = DateTimeOffset.Now.AddMinutes(-5)
                },
                new AndroidStyleMessage
                {
                    Text = "Morning! Ready for the stand-up?",
                    Person = null, // null = sent by the local user (me)
                    Timestamp = DateTimeOffset.Now.AddMinutes(-2)
                }
            ]
        }
    }
};
await LocalNotificationCenter.Current.Show(notification);
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Person` | `AndroidStylePerson` | The local user receiving the notification. `Name` is required. |
| `ConversationTitle` | `string?` | Title shown above the message thread (alias for `ContentTitle`). |
| `IsGroupConversation` | `bool` | Set `true` for group chats (sender name is shown per message). |
| `Messages` | `IList<AndroidStyleMessage>` | Messages in chronological order. |

### AndroidStylePerson

| Property | Type | Description |
|----------|------|-------------|
| `Name` | `string` | Display name (required). |
| `Key` | `string?` | Unique identifier used to deduplicate across notifications. |
| `IsBot` | `bool` | Whether this person is an automated agent. |
| `IsImportant` | `bool` | Mark as important (may bypass Do Not Disturb). |

### AndroidStyleMessage

| Property | Type | Description |
|----------|------|-------------|
| `Text` | `string` | Message body. |
| `Timestamp` | `DateTimeOffset` | When the message was sent. |
| `Person` | `AndroidStylePerson?` | Sender. `null` means the local user (the value of `Person` on the style). |

---

## Media Style

`AndroidMediaStyle` is designed for media playback notifications. It presents the notification's action buttons as transport controls and can show up to three of them in the compact (collapsed) view.

```csharp
using Plugin.LocalNotification.Core.Models;
using Plugin.LocalNotification.Core.Models.AndroidOption;

// Register actions as a category first (see Notification Actions guide)
var notification = new NotificationRequest
{
    NotificationId = 202,
    Title = "Now Playing",
    Description = "Dark Side of the Moon — Pink Floyd",
    CategoryType = NotificationCategoryType.Status, // category with Previous, Play/Pause, Next actions
    Android =
    {
        Style = new AndroidMediaStyle
        {
            // Show actions at index 0 (Previous), 1 (Play/Pause), 2 (Next) in compact view
            ShowActionsInCompactView = [0, 1, 2]
        }
    }
};
await LocalNotificationCenter.Current.Show(notification);
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ShowActionsInCompactView` | `int[]?` | 0-based indices of the added actions to show in the compact view. Android allows up to 3. |
| `ContentTitle` | `string?` | Overrides the notification title in the expanded view. |
| `SummaryText` | `string?` | Footer/summary text. |

---

## Chronometer (Timer Display)

You can replace the notification's timestamp with a running stopwatch or countdown using the `UsesChronometer` and `ChronometerCountDown` properties on `AndroidOptions`. These work independently of the style classes.

```csharp
var notification = new NotificationRequest
{
    NotificationId = 203,
    Title = "Workout Timer",
    Description = "Time elapsed",
    Android =
    {
        When = DateTimeOffset.Now,            // The reference point
        UsesChronometer = true,               // Show as running timer
        ChronometerCountDown = false          // Count up from When (true = count down to When)
    }
};
await LocalNotificationCenter.Current.Show(notification);
```

> `ChronometerCountDown` requires Android API 24 (Android 7.0) or higher. On earlier API levels the property is silently ignored and the timer always counts up.

---

## Colorized Background

Setting `Colorized = true` fills the notification background with the colour specified by `AndroidOptions.Color`. This is most visible on devices running Android 9+. It works best with `AndroidMediaStyle` or when `Ongoing = true`.

```csharp
var notification = new NotificationRequest
{
    NotificationId = 204,
    Title = "Driving Mode",
    Android =
    {
        Color = new AndroidColor(unchecked((int)0xFF1976D2)), // Material Blue 700
        Colorized = true,
        Ongoing = true
    }
};
await LocalNotificationCenter.Current.Show(notification);
```

---

## Default Behaviour (no style set)

When `AndroidOptions.Style` is `null` (the default), the plugin automatically chooses:

- **BigPicture style** — when `NotificationRequest.Image` is set.
- **BigText style** — when `NotificationRequest.Description` is non-empty (no image present).
- **No style** — when both image and description are absent.

#### Two Options to resolve this

Remove all the other TargetFrameworks other than Android and iOS

or

Add preprocessor directives for the supported platforms when calling UseLocalNotification

```cs
using Plugin.LocalNotification;

public static class MauiProgram
{
	public static MauiApp CreateMauiApp()
	{
		var builder = MauiApp.CreateBuilder();
		builder
			.UseMauiApp<App>()
#if ANDROID || IOS || MACCATALYST || WINDOWS
            .UseLocalNotification()
#endif
            .ConfigureFonts(fonts =>
			....
		return builder. Build();
	}
}
```
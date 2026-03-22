Switching JSON Serializer and using Newtonsoft.Json by implementing `INotificationSerializer` from `Plugin.LocalNotification.Json`

```cs
using Newtonsoft.Json;
using Plugin.LocalNotification.Json;

public class MyNotificationSerializer : INotificationSerializer
{
	public virtual TValue Deserialize<TValue>(string json)
	{
		return JsonConvert.DeserializeObject<TValue>(json);
	}

	public virtual string Serialize<TValue>(TValue value)
	{
		return JsonConvert.SerializeObject(value);
	}
}    
```

```cs
using Plugin.LocalNotification;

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
                        	config.SetSerializer(new MyNotificationSerializer());
			});
                return builder.Build();
	}
}
```
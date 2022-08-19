Switching Jason Serializer and use Newtonsoft.Json when implementing INotificationSerializer 

```cs
using Newtonsoft.Json;

public class MyNotificationSerializer : INotificationSerializer
{
	public virtual TValue Deserialize<TValue>(string json)
	{
		return JsonConvert.DeserializeObject<TValue>(json);
	}

	public virtual string Serialize<TValue>(TValue value)
	{
		return JsonSerializer.Serialize(value);
	}
}    
```

```cs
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
                        	config.SetSerializer(new MyNotificationSerializer())
			});
                return builder.Build();
	}
}
```
Since Xamarin.Forms does not support splashscreen itself, adding new Splashscreen Activity often "breaks" the component initialization at startup

In order to make the NotificationTapped event working, you must pass the data from the original Intent (SplashScreen Activity) to your Main Activity intent.

```cs
[Activity(Theme = "@style/SplashTheme",
        NoHistory = true ,
        MainLauncher = true)]
    public class SplashActivity : Activity
    {        
        protected override void OnCreate(Bundle savedInstanceState)
        {
            base.OnCreate(savedInstanceState);

            var data = Intent.GetStringExtra(NotificationCenter.ReturnRequest);
            var mainIntent = new Intent(Application.Context, typeof(MainActivity));

            mainIntent.SetFlags(ActivityFlags.SingleTop);
            if (!string.IsNullOrWhiteSpace(data))
            {
                mainIntent.PutExtra((NotificationCenter.ReturnRequest, data);
            }

            StartActivity(mainIntent);
        }
    }
```

Also look at https://progrunning.net/best-way-to-create-a-splash-screen-in-xamarin-forms-android-project/ 

You can override OnCreate or OnResume in SplashActivity.
Also Add LaunchMode = LaunchMode.SingleTask to MainActivity this is to prevent the app from relaunching upon notification tapped

Thank you @jslachta, @thomasgalliker, @angelru and @maxchu92
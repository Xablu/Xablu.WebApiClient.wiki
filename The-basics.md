To be able to use the WebApiClient you first need to register the OS specific handlers like this:

```c#
Mvx.RegisterSingleton<IWebApiClient>(new WebApiClient(Settings.ApiBaseUrl, () => new NSUrlSessionHandler()));
```

Register Android Handler in MvvmCross

```c#
Mvx.RegisterSingleton<IWebApiClient>(new WebApiClient(Settings.ApiBaseUrl, () => new AndroidClientHandler()));
```

After this registration your able to use the WebApiClient in it's basic form like this:


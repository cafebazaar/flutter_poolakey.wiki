You must call this method before any other methods of this library.

```dart
await FlutterPoolakey.init("Your RSA KEY", onDisconnected: () { /*reconnect here*/ });
```


The first parameter is `inAppBillingKey` is the RSA key which you can find in your (pishkhan panel)[https://pishkhan.cafebazaar.ir].
You can also disable the local security check (only if you are using Bazaar's REST API)
by passing null in `inAppBillingKey`.

You should listen to `onDisconnected` callback and call `FlutterPoolakey.init` to reconnect again.

This function may return an error, you should handle the error and check the stacktrace to resolve it.
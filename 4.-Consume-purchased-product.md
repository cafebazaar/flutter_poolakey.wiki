Consume a purchased product using below function:

```dart
await FlutterPoolakey.consume(purchaseToken);
```

It consumes a product that you defined consumable in your business logic.
If you consume a product, the user can buy that product again.
Otherwise, users can only buy a purchasable product once.

If any error happened it throws a `PlatformException` with a stacktrace.
You must handle the error with your logic.

`purchaseToken` is the purchase identifier

It returns true if the process is successful
1. Download.

    ```groovy
    compile 'com.github.ivbaranov:rxbluetooth:0.1.6'
    ```
Snapshots of the development version are available in [Sonatype's `snapshots` repository][snapshots].

2. Declare permissions:

   ```xml
   <uses-permission android:name="android.permission.BLUETOOTH" />
   <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
   ```

3. Create `RxBluetooth` instance.

4. Check if bluetooth is currently enabled and ready for use.
   ```java
   if  (!rxBluetooth.isBluetoothAvailable()) {
      // to enable blutooth via startActivityForResult()
      rxBluetooth.enableBluetooth(this, REQUEST_ENABLE_BT);
   }
   ```

5. Have fun.
6. Make sure you are unsubscribing and stopping discovery `OnDestroy()`.

   ```java
   if (rxBluetooth != null) {
         rxBluetooth.cancelDiscovery();
       }
   unsubscribe(rxBluetoothSubscription);
   ```

[snapshots]: https://oss.sonatype.org/content/repositories/snapshots/
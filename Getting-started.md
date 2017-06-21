1. Download.

    ```groovy
    compile 'com.github.ivbaranov:rxbluetooth2:2.0.0-SNAPSHOT'
    ```
1. Declare permissions:
   ```xml
   <uses-permission android:name="android.permission.BLUETOOTH" />
   <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
   // If you intend to run on devices with android 6.0+ you also need to declare:
   <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
   <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
   ```

2. Create `RxBluetooth` instance.
   ```java
   RxBluetooth rxBluetooth = new RxBluetooth(this); // `this` is a context
   ```
3. For android 6.0+ you need location permision.
   ```java
   if (ContextCompat.checkSelfPermission(this, android.Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
        ActivityCompat.requestPermissions(this, new String[]{android.Manifest.permission.ACCESS_FINE_LOCATION}, PERMISSION_REQUEST_COARSE_LOCATION);
   }
   // And catch the result like this:
    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (requestCode == PERMISSION_REQUEST_COARSE_LOCATION) {
            for (String permission : permissions) {
                if (android.Manifest.permission.ACCESS_FINE_LOCATION.equals(permission)) {
                    // Do stuff if permission granted
                }
            }
        }
    }
   ```

4. Check that bluetooth is available and enabled:
   ```java
   // check if bluetooth is supported on your hardware
   if  (!rxBluetooth.isBluetoothAvailable()) {
      // handle the lack of bluetooth support
   } else {
      // check if bluetooth is currently enabled and ready for use
      if (!rxBluetooth.isBluetoothEnabled()) { 
         // to enable bluetooth via startActivityForResult()
         rxBluetooth.enableBluetooth(this, REQUEST_ENABLE_BT);
      } else {
         // you are ready
      }
   }
   ```

5. Have fun.
6. Make sure you are unsubscribing and stopping discovery in `OnDestroy()`:

   ```java
   if (rxBluetooth != null) {
         rxBluetooth.cancelDiscovery();
       }
   unsubscribe(rxBluetoothSubscription);
   ```
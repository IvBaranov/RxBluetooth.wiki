To start discovering devices, call `rxBluetooth.startDiscovery()`. The process is asynchronous and the method will immediately return with a boolean indicating whether discovery has successfully started. The discovery process usually involves an inquiry scan of about 12 seconds, followed by a page scan of each found device to retrieve its Bluetooth name.

To observe discovery 'started' state:

```java
rxBluetooth.observeDiscovery()
      .observeOn(AndroidSchedulers.mainThread())
      .subscribeOn(Schedulers.io())
      .filter(Action.isEqualTo(BluetoothAdapter.ACTION_DISCOVERY_STARTED))
      .subscribe(new Action1<String>() {
        @Override public void call(String action) {
          //
        }
      });
```

Discovery state can be `BluetoothAdapter.ACTION_DISCOVERY_STARTED` or `BluetoothAdapter.ACTION_DISCOVERY_FINISHED`.

To observe both discovery states:

```java
rxBluetooth.observeDiscovery()
      .observeOn(AndroidSchedulers.mainThread())
      .subscribeOn(Schedulers.io())
      .subscribe(new Action1<String>() {
        @Override public void call(String action) {
          // if (action.equals(BluetoothAdapter.ACTION_DISCOVERY_STARTED)) { 
          // ...
        }
      });
```
To start discovering devices, call `rxBluetooth.startDiscovery()`. The process is asynchronous and the method will immediately return with a boolean indicating whether discovery has successfully started.

To observe discovery 'started' state:

```java
rxBluetooth.observeDiscovery()
      .observeOn(AndroidSchedulers.mainThread())
      .subscribeOn(Schedulers.computation())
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
      .subscribeOn(Schedulers.computation())
      .subscribe(new Action1<String>() {
        @Override public void call(String action) {
          // if (action.equals(BluetoothAdapter.ACTION_DISCOVERY_STARTED)) { 
          // ...
        }
      });
```
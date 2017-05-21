## Exceptions

This library could throw:

- RequestException

````php
echo $e;
echo $e->prettify();
echo $e->getCode();
echo $e->getMessage();
echo $e->getType();
echo $e->getLink();
````

## How to use:

First, instance an object as follow:

```php
use Tomloprod\IonicCloud\IonicCloudApi,
    Tomloprod\IonicCloud\Exception\RequestException;


$ionicCloudApi = new IonicCloudApi($ionicProfile, $ionicAPIToken);
```

Then you can interact (*list, remove, create, ...*) with `device tokens`, `messages` and `notifications`.

Remember that all the interactions returns an **ApiResponse** object instance, except __notifications->deleteAll__ that returns an array of **ApiResponse**s.


### [Messages]

**1) Retrieve specific message:**

```php
try {
  $response = $ionicCloudApi->push->messages->retrieve($desiredMessageId);

  // Do what you want with $response->data

} catch(RequestException $e) {
  echo $e;
}
```

**2) Delete a message:**

```php
try {
  $ionicCloudApi->push->messages->delete($desiredMessageId);

  // The message has been deleted.

} catch(RequestException $e) {
  echo $e;
}
```
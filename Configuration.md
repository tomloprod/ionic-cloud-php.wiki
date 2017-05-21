First, make sure you have your `$ionicAPIToken` and your `$ionicProfile`:

- (string) **$ionicAPIToken:** The API token that you must create in *Settings › API Keys* in the [Dashboard](https://apps.ionic.io).

- (string) **$ionicProfile:** The Security Profile tag found in *Settings › Certificates* in the [Dashboard](https://apps.ionic.io)

---

`$ionicProfile` is a string. It's the profile name of your certificate. Go to [ionic.io](http://ionic.io/) and access to `Settings` tab. Inside this, you will see a menu like this:

<img src="https://cloud.githubusercontent.com/assets/7898894/21962900/f83252bc-db2f-11e6-87ce-3f8b89cb575d.png" width="100px" style="width:100px;">

In the `certificates` section you will have your certificates (*for production and development purposes*). The `$ionicProfile` is the name of your certificate.

---

`$ionicAPIToken` is a string too. It's the API token that you can create inside the `API Keys` section from the same menu as the previous image:

<img src="https://cloud.githubusercontent.com/assets/7898894/21962933/6f4bad1c-db30-11e6-8175-ef7e36eb4c13.png" width="500px" style="width:500px;">

If you don't know how to configure your ionic app, you can take a look here: [Setup Ionic Push](http://docs.ionic.io/services/push/#setup)
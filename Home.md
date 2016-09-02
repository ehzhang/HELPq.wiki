1. [Install Meteor](https://www.meteor.com/install)
2. Change the admin password in `private/config.json.template`
3. Facebook login:
    1. Create an `appId` and `secret` on [Facebook](https://developers.facebook.com/apps/)
    2. Add them to `private/config.json.template`
    3. Set enable to `true`
4. Github login:
    1. Create a `clientId` and `secret` on [Github](https://github.com/settings/applications/new)
    2. Add them to `private/config.json.template`
    3. Set enable to `true`
5. Google+ login:
    1. Create `clientId` and `secret` on [Google](https://console.developers.google.com/apis/library?project=_)
    2. Add them to `private/config.json.template`
    3. Set enable to `true`
5. Run `./create_config` to initialize the configuration file (and every time you change it)
6. Run `meteor` in command line to build and run the project
7. Cordova for mobile

If you messed up, run `meteor reset`
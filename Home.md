## The  changes

https://github.com/actonDev/orgzly-android/compare/master...actonDev:feature/vibrate-on-new-line?expand=1

## What for
I wanna be able to be lying with a bluetooth keyboard in my lap and to write.. without looking at the application.
Don't know what will come out of it, but wanna try it :)

## Enabling dropbox suppoer

See and edit the `sample.app.properties` file.
- Create a dropbox `app key` it on https://www.dropbox.com/developers/apps
- fill the relevant part in the `app.properties` file
```
dropbox.app_key = "appkey"

# Same as above, but prefixed with "db-"
dropbox.app_key_schema = "db-appkey"
```
- it's not needed to fill the `dropbox.token` field. (I guess it's only needed for the tests)
# Release

## Creating icons (one time)

```bash
flutter pub run flutter_launcher_icons:main
```


## Sign and release

Put the signing key on local disk.
Add a `key.properties` file in the android folder with the values

```
storePassword=password
keyPassword=password
keyAlias=key
storeFile=keypathAbs
```

```bash
make release
```
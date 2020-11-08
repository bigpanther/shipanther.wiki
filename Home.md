Welcome to the shipanther wiki!

## Code generation for the api

1. Get the latest openapi spec
1. Generate the code with 
```bash
flutter pub run build_runner build --delete-conflicting-outputs
```
3. Fix some enums that have spaces in values
1. Format the code
```bash
dart format .
```

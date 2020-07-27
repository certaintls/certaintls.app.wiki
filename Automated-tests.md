# Automated tests in this project

## Unit tests

* https://github.com/certaintls/certaintls.app/blob/master/test/dependecy_test.dart

## Build tests

Using https://github.com/subosito/flutter-action to run:

* flutter build
* flutter test
* flutter build windows (upcoming)
* flutter build macos (upcoming)

## Other tests

* Verify/test each certificate in Windows latest release against Microsoft CA publication, and only upload the verified certificates to Drupal backend
* Verify/test each certificate in MacOS latest release against Apple CA publication, and only upload the verified certificates to Drupal backend
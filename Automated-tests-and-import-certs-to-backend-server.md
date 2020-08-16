# Automated tests in this project

## Unit tests

* https://github.com/certaintls/certaintls.app/blob/master/test/dependecy_test.dart

## Build tests

Using https://github.com/subosito/flutter-action to run:

* flutter build
* flutter test
* flutter build windows (upcoming)
* flutter build macos (upcoming)

## Operational tests

* Verify/test each certificate in Windows latest release against Microsoft CA publication, and only upload the verified certificates to Drupal backend, [see](https://github.com/certaintls/certaintls.app/blob/master/test/windows_check_certificates.dart#L38)
* Verify/test each certificate in MacOS latest release against Apple CA publication, and only upload the verified certificates to Drupal backend, [see](https://github.com/certaintls/certaintls.app/blob/master/test/macos_check_certificates.dart#L30)

## Github.com secrets
In order for github.com pipeline to access https://certaintls.app backend server, OAuth2 secrets need to be set up, using [Github secrets](https://docs.github.com/en/actions/configuring-and-managing-workflows/creating-and-storing-encrypted-secrets). It is similar to variables in `example.env`, below secrets are currently set up on [certaintls.app](https://github.com/certaintls/certaintls.app) repository:

* ANDROID_OAUTH2_ID
* ANDROID_OAUTH2_SECRET
* MAC_OAUTH2_ID
* MAC_OAUTH2_SECRET
* MOZ_OAUTH2_ID
* MOZ_OAUTH2_SECRET
* WIN_OAUTH2_ID
* WIN_OAUTH2_SECRET

The reason we set up one pair of OAuth2 credentials for each root certificate program is that in case of any compromise, the backend server has the ability to shut down a specific pipeline while keeping others continue working.
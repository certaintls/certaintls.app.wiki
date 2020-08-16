## Chart

| OS  | System Root Certificates | User Installed Certificates | Certificate Revocation |
| ------------- | ------------- | ------------- | ------------- |
| Android | Supported :heavy_check_mark: | Not Supported :no_entry: <sup>1, 2</sup>  | Not Supported :no_entry: |
| iOS | Not Supported :no_entry: <sup>3</sup> | Not Supported :no_entry: <sup>3</sup> | Not Supported :no_entry: |
| MacOS | Supported :heavy_check_mark:  | Supported :heavy_check_mark: | Supported :heavy_check_mark: |
| Windows | Supported :heavy_check_mark: | Supported :heavy_check_mark: | Supported :heavy_check_mark: |
| Linux | TBA :pray: | TBA :pray: | TBA :pray: |

1. Android user installed certificates are stored at [/data/misc/keychain/cacerts-added](https://stackoverflow.com/a/35132508/1966269), but /data folder is [only accessible when the device is rooted](https://stackoverflow.com/a/5088184/1966269)
1. User installed certificates are not trusted by default on [Android 7 Nougat or above](https://android-developers.googleblog.com/2016/07/changes-to-trusted-certificate.html), and not accessible, using Android native API either, [more details](https://stackoverflow.com/a/40743463/1966269) 
1. iOS apps do not even have read access to system certificates, [see](https://stackoverflow.com/a/42611526/1966269)
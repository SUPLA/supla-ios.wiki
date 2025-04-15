Steps to build the LibSuplaClient.xcframework for iOS development:

1. Checkout the [supla core](https://github.com/SUPLA/supla-core) repository
2. Go to `supla-core/supla-client/Tools/openssl` and build openssl (v 3.0.16)

    `./build_openssl.sh -t8 -s 18.4`
3. Go up to `supla-core/supla-client/Tools` and build supla client

    `./build_ios.sh -t 8 -o /tmp/openssl-3.0.16-iPhoneOS-arm64/include -s 18.4`

    _The path `/tmp/openssl-3.0.16-iPhoneOS-arm64/include` is created by the build_openssl.sh script by default_

4. Copy created XCFramework to project. Path to XCFramework is written by build script:

    `[INFO] XCFramework created: /.../supla-core/supla-client/Tools/../Release/LibSuplaClient.xcframework`
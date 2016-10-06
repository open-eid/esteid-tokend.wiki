# EstEID.tokend

For general reading on Tokend background, please see [OpenSC.tokend](https://github.com/OpenSC/OpenSC.tokend#history-of-tokend-support-in-os-x). It also describes the build-time dependency on binary-only components necessary to build a tokend, distributed in the build folder.

## Logging / Debugging

```
touch /tmp/esteid-tokend.log
chmod 766 /tmp/esteid-tokend.log
```

## Building on macOS Sierra (10.12)
OpenSSL has been deprecated as a system API since OSX 10.7 (July 2011) and since Xcode 7 (September 2015) OpenSSL headers have been removed from the SDK-s. The version of OpenSSL available on OSX has always been pre-historic.

Current codebase depends on OpenSSL for certificate parsing and some other tasks, thus it needs to be included statically, until refactoring has been made to not depend on OpenSSL.

## Building OpenSSL

```
git clone --depth=1 https://github.com/openssl/openssl.git -b OpenSSL_1_0_2-stable
cd openssl
KERNEL_BITS=64 ./config --prefix=$PWD/../target -mmacosx-version-min=10.9 no-shared no-ssl2 no-idea no-dtls no-psk no-srp  no-apps
make depend
make install_sw
cd ..
```

## Build EstEID.tokend
```
git clone --recursive https://github.com/open-eid/esteid-tokend
cd esteid-tokend
make SIGNCERT="YourDeveloper ID"
```

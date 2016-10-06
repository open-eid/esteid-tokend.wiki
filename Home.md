# EstEID.tokend

### Logging / Debugging in esteid-tokend driver

```
touch /tmp/esteid-tokend.log
chmod 766 /tmp/esteid-tokend.log
```

## Building on macOS Sierra (10.12)
OpenSSL has been deprecated as a system API since OSX 10.7 (July 2011) and since Xcode 7 (September 2015) OpenSSL headers have been removed from the SDK-s. The version of OpenSSL available on OSX has always been pre-historic.

Current codebase depends on OpenSSL for certificate parsing and some other tasks, thus it needs to be included statically, until refactoring has been made to not depend on OpenSSL.

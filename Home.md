Welcome to the esteid-pkcs11 wiki!

### Logging / debugging the pkcs11 driver

* OS X

    touch $TMPDIR/esteid-pkcs11.log

* Linux 

    touch /tmp/esteid-pkcs11.log

* Windows

    If you have a TEMP environment variable set, the log will be appended to file 
    %TEMP%/esteid-pkcs11.log

    Otherwise logs will be appended to c:/esteid-pkcs11.log

### Card recognition

The current esteid-pkcs11 driver uses smartcardpp as it's underlying implementation which in turn uses ATR's to internally recognize the current version of the card. See https://github.com/open-eid/smartcardpp/wiki for details.
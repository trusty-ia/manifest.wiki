## Currently supported platform under validations:

Atom: Intel Joule 570x

More open platforms are being added.

## Downloading the source code
The source code is managed with same repo tool chain as Google AOSP (Android Open Source Project).

### Getting the repo script
`curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo`

`chmod a+x ~/bin/repo`

### Using https protocols:
`mkdir trusty-ia`

`cd trusty-ia`

`repo init -u https://github.com/trusty-ia/manifest`

### Sync Code
`repo sync`

## Building the image
`make`

or enable the parallel making

`make -j5`

You will find the built binaries in out folder.

out/ikgt is the home folder for hypervisor and out/trusty is the home folder for trusty os.

## Flashing
Currently trusty bundle (ikgt hypervisor and trusty os) requires the integration with Android to make it functional. It is in plan to provide a reference AOSP code base with Trusty support based on [Android IA](https://github.com/android-ia/manifest/wiki#downloading-the-source-code). 

## Subscription
https://lists.01.org/mailman/listinfo/trusty-ia

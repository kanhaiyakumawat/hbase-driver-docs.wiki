This is pretty much straight forward and we need to follow the guideline provided [here](https://github.com/google/protobuf#c-installation---unix)
We need to basically install the dependent libraries and run the autogen.sh as we are downloading the protobuf code from github. Then run the commands

```
    $ ./configure
    $ make
    $ make check
    $ sudo make install
    $ sudo ldconfig # refresh shared library cache.
```
**Make Sure the ```$make check ``` succeeds, otherwise it may not behave properly.**

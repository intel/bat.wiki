### Environment
BAT is an optional module in alsa-utils package. Besides dependencies required by alsa-utils, BAT need support from several libs:
  * libfftw3.so
  * libpthread.so
  * libm.so
  * libtinyalsa.so(optional)

We list packages required for BAT building under Ubuntu 14.04.02.

* alsalib:

        $ sudo apt-get install libasound2-dev

* building dependencies of alsa-utils:

        $ sudo apt-get build-dep alsa-utils

* fftw3 lib for FFT analyze:

        $ sudo apt-get install libfftw3-dev

* tinyalsa lib: (optional, if you want tinyalsa support with -t option, which is not supported till V0.2)

        $ git clone https://github.com/tinyalsa/tinyalsa.git

        $ cd tinyalsa; make all

        $ sudo cp include/tinyalsa/asoundlib.h /usr/include/tinyalsa/asoundlib.h

        $ sudo cp libtinyalsa.so /usr/lib/x86_64-linux-gnu

        (or i386-linux-gnu for 32bits system)

### Install
By default BAT is enabled in alsa-utils package. User can disable BAT by apply --disable-bat option on ./gitcompile and ./configure commands.

        $ ./gitcompile

        $ ./configure

        $ make

        $ sudo make install
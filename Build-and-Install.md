### Environment
We list packages required for BAT building under Ubuntu 14.04.02:

* The building dependencies of alsa-utils.

        $ sudo apt-get build-dep alsa-utils

* (Optional) The fftw3 lib for FFT analyze. On a platform with no fftw3 lib installed, BAT can also be built and run, but the data analysis module will not functional.

        $ sudo apt-get install libfftw3-dev

* (Optional) The tinyalsa lib support. Use configure option "--enable-alsabat-backend-tiny" to use alsabat as backend lib instead of ALSA.

        $ git clone https://github.com/tinyalsa/tinyalsa.git

        $ cd tinyalsa; make all

        $ sudo cp include/tinyalsa/asoundlib.h /usr/include/tinyalsa/asoundlib.h

        $ sudo cp libtinyalsa.so /usr/lib/x86_64-linux-gnu

        (or i386-linux-gnu for 32bits system)

### Install
BAT is installed together with other component in alsa-utils package. To disable BAT when install alsa-utils, use option "--disable-bat".

        $ ./gitcompile

        $ ./configure

        $ make

        $ sudo make install
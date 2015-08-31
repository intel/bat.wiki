### Environment
In Ubuntu, please install following packages:

* GNU autotools:

        $ sudo apt-get install gnome-common

* fftw3 lib for FFT analyze:

        $ sudo apt-get install libfftw3-dev

* alsalib:

        $ sudo apt-get install libasound2-dev

* tinyalsa lib: (optional, if you want tinyalsa support with -t option)

        $ git clone https://github.com/tinyalsa/tinyalsa.git

        $ cd tinyalsa; make all

        $ sudo cp include/tinyalsa/asoundlib.h /usr/include/tinyalsa/asoundlib.h

        $ sudo cp libtinyalsa.so /usr/lib/x86_64-linux-gnu

        (or i386-linux-gnu for 32bits system)

### Install
        $ ./autogen.sh

        $ ./configure

        $ make

        $ sudo make install
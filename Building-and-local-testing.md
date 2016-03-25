### Environment
We list packages required for BAT building under Ubuntu 14.04.02:

* The building dependencies of alsa-utils.

        $ sudo apt-get build-dep alsa-utils

* (Optional) The libfftw3 library for FFT analyze. BAT will detect the libfftw3.so in system when compile, if not found, the data analysis module will not functional.

        $ sudo apt-get install libfftw3-dev

* (Optional) The tinyalsa library support. Use configure option "--enable-alsabat-backend-tiny" to use alsabat as backend lib instead of ALSA.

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

### Testing
After install, a bash script can be used to test basic alsabat features. You need to loopback connect the line-in and the line-out port on your computer, and run

        $ alsabat-test.sh plughw:1,0 plughw:1,0

The parameters are for playback device and capture device. If they are the same device, the second parameter can be ignored. If no paramater, the script will use "default" as default device name.
Your hardware may not support all features so some cases may fail. With the command above, In my Haswell PC, 20/20 cases passes with ALSA backend, and 14/20 cases passes with tinyalsa backend.
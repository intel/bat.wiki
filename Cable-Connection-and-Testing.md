### Audio Ports
PC/laptop/tablet/smart phone and other devices usually supports multiple audio ports:
  * DP
  * HDMI
  * Line in
  * Line out
  * Combo (mono mic + dual hp)
  ...

### Line-out to line-in loop back connection
For line-out/line-in port, we can set up a loop back route with a TRS-TRS cable directly.
![bat-lineout-to-linein-loopback-connection](https://cloud.githubusercontent.com/assets/10491584/10355390/de30a69e-6d9d-11e5-9020-0359af828221.png)

We can also use DP/HDMI audio paths by converting digital port into analog port:
  * DP ---> Line-out port on DP monitor
  * HDMI ---> Line-out port on HDMI monitor

Line-out to line-in loop back connection usually supports 2 channels.

### Combo loop back connection
For combo port, an RC filter is required for isolating between hp out and mic in.

Pick up either way for loopback connection:

![combo loopback](https://cloud.githubusercontent.com/assets/10491584/9751562/f61915ba-56d8-11e5-9a0b-e547fb1c9c61.png)

or

![combo loopback1](https://source.android.com/devices/audio/images/loopback_circuit.png)

(please refer to https://source.android.com/devices/audio/loopback.html)

Combo loop back connection usually supports only 1 channel, due to the mono mic.

### Testing example
* Play and capture
  * Playback though COMBO hp port, and capture from COMBO mic port:

          $ bat -D plughw:0,0 -c 1 --file test.wav

        or

          $ bat -P plughw:0,0 -C plughw:0,0 -c 1 -F 997
* Single line mode
  * Playback through DP port, and capture from line in port on another machine:

        playback machine:

          $ bat -P plughw:0,3 -c 2 -F 250,500 -n 0

        capture machine:

          $ bat -C plughw:1,0 -c 2 -F 250,500
* If target frequency (set by option "-F". 997 Hz by default) be detected, return 0. Otherwise return error code.

          $ ./bat -D plughw:1,0 -c 2 -F 250,500

          bat version 0.01

          Entering playback thread (ALSA).
          Playing generated audio sine wave
          Entering capture thread (ALSA).
          Recording ...
          Playback completed.
          Capture completed.

          BAT analysed signal has 88200 frames at 44100 Hz, 2 channels, 2 bytes per sample

          Channel 1 - Checking for target frequency 250.00 Hz
          Detected peak at 250.50 Hz of 43.28 dB
            Total 45.9 dB from 250.00 to 250.50 Hz
            PASS: Peak detected at target frequency
          Detected at least 1 signal(s) in total

          Channel 2 - Checking for target frequency 500.00 Hz
          Detected peak at 500.50 Hz of 44.87 dB
            Total 45.8 dB from 500.00 to 500.50 Hz
            PASS: Peak detected at target frequency
          Detected at least 1 signal(s) in total

          Return value is 0
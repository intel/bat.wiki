Welcome to the bat wiki!
## Introduction
BAT (Basic Audio Tester) is a simple command line utility intended to automate audio driver and sound server QA testing with no human interaction. BAT works by playing an audio stream and capturing the same stream in either a digital or analog loop back. It then compares the captured stream to the original to determine if the test case passes or fails. BAT is intended to be part of the alsa-utils package found in most distributions and is intended for anyone developing audio driver or sound server software or firmware under Linux.

## Infrastucture
![BAT Infrastructure](https://cloud.githubusercontent.com/assets/10491584/9727863/080c65d6-5636-11e5-84f1-24883647650f.png)
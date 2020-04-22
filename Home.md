Welcome to the espeak-ng wiki!

## Build espeak-ng

```
sudo rm -rf /usr/share/espeak-ng-data
sudo apt-get remove espeak-ng-data espeak-ng
git clone https://github.com/wannaphong/espeak-ng.git
sudo apt-get install libpcaudio-dev
cd espeak-ng
./autogen.sh
./configure --prefix=/usr
make
sudo make LIBDIR=/usr/lib/x86_64-linux-gnu install
```


## Build Thai
```
make phsource/phonemes.stamp
make tha
sudo make install
```

### Test
- play `espeak-ng -v tha --stdout "ปลา" | paplay`
- save .wav `espeak-ng -v tha --stdout "คน" -w คน.wav`


## Rebuild
```
sudo rm -rf /usr/share/espeak-ng-data
make clean
make phsource/phonemes.stamp
make tha
sudo make install
```
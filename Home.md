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
make th
sudo make install
```

### Test
- play `espeak-ng -v th --stdout "ปลา" | paplay`
- save .wav `espeak-ng -v th --stdout "คน" -w คน.wav`
- ipa `espeak-ng -q -v th --ipa "คน"`


## Rebuild
```
sudo rm -rf /usr/share/espeak-ng-data
make clean
make phsource/phonemes.stamp
make th
sudo make install
```
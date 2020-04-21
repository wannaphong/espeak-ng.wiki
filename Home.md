Welcome to the espeak-ng wiki!

## Build Thai
```
make phsource/phonemes.stamp
make tha
sudo make install
```

### Test
`espeak-ng -v tha --stdout "ปลา" | paplay`
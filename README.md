# My Pal Scout and Violet Modulation
My personal findings, will receive continued updates.
**You can use this for anything if you want, it's mainly just notes for myself. Disclaimer: educational purposes only.**
---
The new Scout and Violet toys transfer data via headphone jack, and I being a nerd found this very cool. I noticed weird beeping sounds when I forgot to plug in the toy, which resembled something like dial up internet (even though that was like 20 years before I was born). So I decided to study it!
## Prior knowledge-
This is what i've found at the start, from inspecting the website's source code:
- The customized audio is called a "playlist" and uses some form of encrypted backend (the logic is php.)
- The playlists follow the format of `x-y-z-name.mp3`, where `x-y-z` stands for the selected option's index value when selecting, and `name` is the defined **spelling**. The options in the user-friendly form are inverted from their order on the mp3.
- There is a database of names in a csv file, which leapfrog themselves mentioned regular updates to... But the toy is obviously not updated. _Foreshadowing for mods!_
- The playlist is stored in user cache.
## Deeper-
My observations after converting the mp3 to wav in Audacity and running it through a radio hacker I found on this site:
- The raw hex of the file has no obvious pattern or parameters. This aligns with the repetition of the site's "testcalibration" file to prepare the Scout for customization.
- But the waveform suspiciously resembles an audio modulation, and after digging I've decided that it's some form of **binary encoded in PSK!!!**
- I've viewed past articles on the 2009 version of Scout modding, and in the future I'll use those as a reference. But they point to a "header" in the raw flash with audio compressed with **ttcomp** which is used historically with VTech products.
## I have no life-
This is what happens when you give a 13 year old computer access and way too much freetime:
- I've experimented and I found that the index of options, as well as the name spelling, does NOT affect the time on the generated file at all.
- The longest **SPOKEN** name I could find was "Elizabeth-mary" I believe, after searching the whole csv file. help-
- And it increased the audio length by like 20 seconds.
# Conclusion
All of this points to some way to actually mod the toy, but it seems it'll only work for the spoken name. However I'm fascinated by even the littlest things and if I can figure it out, I will be satisfied (until I start my next project). 
I'd also like to experiment with giving higher index options and characters above the 32 limit for spelling. It will probably break something, so that's why I have spares..!!! 
## Other "useful" facts-
- I have both english and foreign Scouts and Violets. When put into test mode, some song lyrics aren't listed at all, only the instrumental. This is in songs with personalized names and choices.
- Additionally the alphabet isn't said, but I believe it's wired into the toy's firmware.

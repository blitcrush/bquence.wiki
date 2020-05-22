# Welcome to bquence!

bquence is a powerful audio sequencing engine originally designed for professional use at [blitcrush](https://blitcrush.com). This website contains bquence's documentation, including a [quick-start tutorial](quick-start), [how-to reference/FAQ](how-to), and detailed [setup](setup) and [configuration](configuration) guides. Users new to bquence are encouraged to consult the feature summary below and then proceed to the [quick-start guide](quick-start), which walks through a basic project using bquence.

bquence is open-source and [available on GitHub](https://github.com/blitcrush/bquence).

## Features

* Minimalist, standalone implementation independent of any DAW, mixer, effects, or audio engine
* Liberally licensed, available under your choice of either Public Domain (Unlicense) or MIT No Attribution
* Multiple playheads (and tracks) simultaneously active in the same session
* Independent time stretching and pitch shifting of individuals clips, synchronized to master tempo
* Safe arrangement editing during playback
* Safe master tempo change during playback
* Loads any audio format supported by [miniaudio](https://github.com/dr-soft/miniaudio)
* Hybrid preload + streaming system buffers the beginnings of audio clips and streams the rest from the disk, enabling low memory consumption while maintaining glitch-free playback under reasonable system conditions

## Credits

bquence uses [miniaudio](https://github.com/dr-soft/miniaudio) by David Reid, [QueueWorld](https://github.com/RossBencina/QueueWorld) by Ross Bencina, and [SoundTouch](https://surina.net/soundtouch/) by Olli Parviainen. Please ensure that you abide by their respective license terms as you use bquence.

We hope you thoroughly enjoy your experience with bquence! Please [report any issues](https://github.com/blitcrush/bquence/issues) you encounter - your feedback is always appreciated.
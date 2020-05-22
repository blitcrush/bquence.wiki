# Setting up bquence

bquence is a cross-platform library, usable with any modern C++ compiler. Please bear in mind that, for now, its maintainer is primarily developing using Visual Studio on Windows, so testing on other platforms may not occur quite as frequently. If you encounter any issues while using bquence on any platform, please report them on [the GitHub issue tracker](https://github.com/blitcrush/bquence/issues).

## Installing dependencies

As with most C++ libraries, the most difficult part of using bquence is setting up its dependencies. The good news is that you'll only have to do this once when you begin a new project. Let's get started:

### miniaudio

bquence uses [miniaudio](https://github.com/dr-soft/miniaudio) to decode audio files. Thankfully, miniaudio is a header-only library and requires no system installation - simply [download the latest header](https://raw.githubusercontent.com/dr-soft/miniaudio/master/miniaudio.h) and add it to your project's include path.

In only one of the C++ files in your project - most likely ``main.cpp`` - you'll need to include the following code:

``` cpp
// Enables .flac decoding
#define DR_FLAC_IMPLEMENTATION
#include "../extras/dr_flac.h"

// Enables .mp3 decoding
#define DR_MP3_IMPLEMENTATION
#include "../extras/dr_mp3.h"

// Enables .wav decoding
#define DR_WAV_IMPLEMENTATION
#include "../extras/dr_wav.h"

#define MINIAUDIO_IMPLEMENTATION
#include "../miniaudio.h"
```

### QueueWorld

bquence uses [QueueWorld](https://github.com/RossBencina/QueueWorld) to synchronize its audio and I/O threads. Like miniaudio, QueueWorld is added to your project in source form and requires no system installation. [Download the latest QueueWorld distribution](https://github.com/RossBencina/QueueWorld) from GitHub, add the files in its ``include`` folder to your project's include path, and add the contents of its ``src`` folder to your project's list of source files.

### SoundTouch

[SoundTouch](https://surina.net/soundtouch) is the most complicated dependency to set up. bquence uses SoundTouch as a dynamic/shared library, so it must be compiled into binary form separately from your project, and then linked afterwards.

The easiest way to accomplish this is via a package manager. Microsoft's open-source [vcpkg](https://github.com/microsoft/vcpkg) tool provides the exact ``SoundTouchDLL.h`` interface used by bquence, so you can just follow [these directions](https://github.com/microsoft/vcpkg/blob/master/README.md#quick-start) to set up vcpkg. Once vcpkg is ready installed, run ``vcpkg install soundtouch``.

If you're using Visual Studio, then all vcpkg packages should be immediately accessible to your project with no additional configuration. (An IDE restart may be required if you installed vcpkg or SoundTouch while the IDE was open). vcpkg has additional instructions for integrating with [CMake](https://github.com/microsoft/vcpkg/blob/master/docs/examples/installing-and-using-packages.md#cmake) and [other build systems](https://github.com/microsoft/vcpkg/blob/master/docs/users/integration.md).

If you don't want to use vcpkg, you might be able to get SoundTouch through your preferred package manager. In this case, please be sure that the package you install provides the ``SoundTouchDLL.h`` interface and shared library. Alternatively, you can build the SoundTouch library yourself, although that approach is outside the scope of this document. Please visit the [SoundTouch README](https://www.surina.net/soundtouch/README.html) for more information about manually building SoundTouch.

## Installing bquence

Like miniaudio and QueueWorld, bquence is added to your project in source form. [Download the latest bquence distribution](https://github.com/blitcrush/bquence) from GitHub, add the files in its ``lib/include`` folder to your project's include path, and add the contents of its ``lib/src`` folder to your project's source file list.

## Congratulations!

You are now ready to begin using bquence! Thank you for accomodating this admittedly rather cumbersome list of requirements, and please don't hesitate to [reach out](https://github.com/blitcrush/bquence/issues) if you've thought of a way to streamline this setup process.

If you're new to bquence, please check out the [quick-start tutorial](quick-start). If you've used bquence before or already browsed the examples, you might still be interested in reading our [how-to FAQ](how-to) to refresh yourself on recommended usage practices.
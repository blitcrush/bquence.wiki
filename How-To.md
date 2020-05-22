There is a common set of tasks, beyond what is covered in the [quick-start tutorial](quick-start), which most sequencing applications are required to perform. bquence can be used to implement all of these behaviors, and this document quickly summarizes suggested ways to accomplish these tasks with bquence.

(If you've thought of a common sequencer use case that isn't listed here, please report it in our [issue tracker](https://github.com/blitcrush/bquence/issues)).

## Create a bquence session

``` cpp
bq::World *world = new bq::World(playback channel count, playback sample rate);
```

## Destroy a bquence session

``` cpp
// Stop audio callback
// Destroy IO thread
delete world;
```

## Synchronize session with frontend

bquence's data model is designed in such a way that you can only send it commands (e.g. insert this clip, or erase this range), but you cannot read data out of it once the command has been executed. This is intentional, to avoid dealing with complicated multi-threading issues in which your frontend code might want access to bquence's data when it needs to stream a clip's audio from a disk or synchronize the sequence with the audio thread.

If your application needs access to sequence data, e.g. to save the current sequence to the disk or render a graphical representation of it, the recommended way to handle that is by maintaining your own copy of the sequence and editing that each time you send bquence a command.

## Reconfigure a bquence session

Once a ``bq::World`` has been created, its playback configuration cannot be modified, so you must destroy it and create a new world with the desired configuration.

When the previous world is destroyed, its sequence data will be destroyed along with it. If there is a possibility your application will need to reconfigure a world, it's important to follow the steps listed above in **Synchronize bquence with frontend** to maintain a backup storage for your sequence. Once the new world has been created, you'll need to re-insert any clips in that backup storage into the new world.

A full cycle of creation, destruction, and recreation might look like this:

``` cpp
bq::World *world = new bq::World(2, 44100);
io_thread.start();
audio_device.start();

audio_device.stop();
io_thread.destroy();
delete world;

world = new bq::World(1, 44100);
io_thread.start();
audio_device.start();

// Now repeatedly call world->insert_clips to re-insert any clips held in backup storage
```

## Change the number of tracks or playheads

Please read the [configuation](https://blitcrush.com/bquence/configuration/) guide, which explains this along with several other less important compile-time options.

## Implement mixing and effects

``` cpp
world->pull_audio(playhead index, track index, pointer to float array of output frames, number of output frames);
```

For maximum flexibility, bquence does not implement its own mixing or effects engines, but provides a mechanism for you to pull PCM frames (samples) from the sequencer and feed them to your mixing engine of choice. ``pull_audio`` (signature above) renders audio from bquence into a given output buffer, so you can iterate over each playhead/track you want to mix, providing a temporary buffer to ``pull_audio`` and then passing that temporary buffer into a mixing or effects engine of your choice.

(The [REPL example](https://github.com/blitcrush/bquence/blob/master/examples/repl.cpp#L29) demonstrates a basic volume-only mixer).

## Load a source audio file

``` cpp
unsigned int song_id = world->add_song("path/to/audio/file.wav", source sample rate, source bpm);
```

It's important to hold onto the ID that ``add_song`` returns, since you'll need to use the ID when inserting clips which reference that file.

## Insert a clip

``` cpp
world->insert_clip(track index, start beat, end beat, fade-in length, fade-out length, pitch shift, first source frame, song ID);
```

The start and end beats are the points on the arrangement timeline at which the clip starts or ends, respectively. Fade lengths are measured in beats from the start/end of the clip. Pitch shift is measured in semitones.

The first source frame is the index of the PCM frame (often referred to as "sample") in the source file from which the clip should begin playing (e.g. 0 is the very beginning of the file, 44100 would be one second from the beginning of a file with a sample rate of 44100, etc).

Song ID is the ID returned by ``add_song`` when the song was first imported into the bquence world.

## Erase a clip

``` cpp
world->erase_clips_range(track index, clip start beat, clip end beat);
```

## Adjust a clip

bquence does not allow clips to overlap each other, so simply inserting a new clip with the desired settings "on top of" the old clip will cause the old clip to be overwritten and its settings to be replaced.

## Resize a clip

Erase the old clip and insert a new one with the start and end beats shifted by the desired amount.

## Manage transport

``` cpp
// Returns the current position (in beats) of the given playhead
world->get_playhead_beat(playhead index);
// Seeks the given playhead to the specified beat
world->set_playhead_beat(playhead index, beat);
```

## Fade on play/pause

To avoid popping noises when playback begins, an application could apply a short fade-in to the audio it receives from ``pull_audio`` over a certain duration. When playback ends, an application could keep calling ``pull_audio`` for a short while after playback should actually stop, applying a short fade-out over this duration.

_(Note: Fades can be set on a per-clip basis - see the "Insert a clip" explanation above. The method explained above is only necessary when an application begins or ends playback.)_

## Manage tempo

``` cpp
world->get_bpm(); // Returns the current master tempo
world->set_bpm(master bpm); // Sets the master tempo
```

## Render a sequence to a file

bquence was designed to stream to an output device, not to dump bulk data into one output file. The simplest way to render a sequence to an audio file would be to treat this as a streaming scenario - maintain an I/O thread as usual, but replace the audio callback with a loop that renders and writes a certain number of frames to the output file each iteration. You'll probably need to throttle this loop so that the I/O thread can keep up with streaming data from the disk, and even that won't guarantee a perfectly clean output file under system strain.

If you're most interested in efficiently rendering sequences to the disk rather than playing them in real-time, it would probably be best to write your own sequence renderer with that use case in mind. That certainly won't require as complex an architecture as bquence implements, and you are of course still free to use bquence for real-time playback alongside your own renderer for exporting!
![build](https://github.com/Archie3d/aeolus_plugin/actions/workflows/build.yml/badge.svg)

# ![aeolus](Resources/icons/icon64.png) Aeolus
Pipe organ emulator using additive synthesis as a **VST, AU, or CLAP plugin** (or a stand-alone executable).

Aeolus was originally developed by Fons Adriaensen and presented in 2004. The original implementation is Linux only and can be found [here](https://kokkinizita.linuxaudio.org/linuxaudio/aeolus/) (or across Linux distribution packages). At present it looks like Aeolus development has been mostly abandoned (but [Organnery](https://organnery.com/) picked up the original Aeolus project to make it run on a Raspberry Pi).

This project leverages the wavetable systhesis part of the original Aeolus, improves on it, and delivers it as a virtual instrument plugin using [JUCE](https://github.com/juce-framework/JUCE) framework, so that it can be run in Windows/macOS/Linux VST3/AU/CLAP hosts.

This implementation contains additional improvements to the sound generation including
- pipes chiff noise on attack;
- new pipe models;
- convolutional reverb.

The original binary format for the pipe models and the organ configuration has been translated (partially) to JSON.

> **Note:** This is a modified fork of [Archie3d/aeolus_plugin](https://github.com/Archie3d/aeolus_plugin), created as a class final project to add better automatic/sequenced organ registration controls for MuseScore Studio 4 by intercepting keyswitches created via staff text. This implementation is described [below in `#musescore`.](musescore) *Original project documentation follows below.*

---
## Implementation notes

This project takes only `addsynth` and `rankwave` modules from the original implementation (the source's been modified though). These modules describe the 64-harmonics additive synth and organ pipes wavetables generation. Plus this repo includes the original `ae0` files that contain the harmonics tables for various pipes in binary format (these are embedded into the plugin's resources). All the new pipe models are encoded in equivalent JSON format.

The rest and the most of the code (including voicing, spatialisation, reverb, etc.) is all new, and it is not based on the original Aeolus, so the sound this plugin produces is different.

The convolution reverb uses impulse responses from the [Open AIR](https://www.openair.hosted.york.ac.uk/) project database.

## MIDI_Control
Sequencer steps are controlled via the program change messages sent on the control MIDI channel (program `0 `corresponds to the first step of the sequencer, `1` - to the second and so on).
> In a DAW you may use `Program` parameter to control the sequencer steps.
> Another way to control the sequencer is via key switches (MIDI notes). The default configuration uses keys **`126` and `127`** (since the default 22 & 23 are used for the musescore implementation) to control the sequencer. These can be changed via the organ configuration file (multiple keys can be assigned for forward and backward actions).

### Musescore

kmw3kx's edits add compatibility with a [community Musescore plugin by eakwarren](https://github.com/eakwarren/KeyswitchCreator) that "automates the creation of keyswitch notes for VST instruments." While this works for articuation symbols, this implementation largely focuses on staff text. 

### CCs:
- `CC 1` modulation wheel enables/disables tremulant
- `CC 7` controls the global volume (on the control MIDI channel) and the volume of each division which has `swell` config flag enabled (on the swell MIDI channel)
- `CC 91` controls the reverb output level
- `CC 98` Stops control
- `CC 123` All notes off (on control MIDI channel or inidividual divisions).

> :point_right: The stops control follows the original Aeolus convention. The control mode is set by the message `01mm0ggg`, where `mm` is the control mode, and `ggg` is the control group (division number, counter from the top starting from `0`).
> Control modes are:
> - `00` Disable the division (all stops are off)
> - `01` Set stop off
> - `10` Set stop on
> - `11` Toggle
>
> Once the control message is received the value of the format `000bbbbb` will execute the selected control mode action on specified stop buton `bbbbb`, counted from `0`.

## Custom organ configuration
Custom organ configuration will be loaded by the plugin if found at `Documents/Aeolus/organ_config.json` location.
> :point_right: The `Documents` folder's exact location depends on the operating system and the user profile.

To create the `organ_config.json` start with [default one embedded into the plugin](Resources/configs/default_organ.json) by copying it to `Documents/Aeolus` folder and renaming to `organ_config.json`.

It is also possible to use custom pipe configs in `.ae0` or `.json` format. These have to be placed to the `Documents/Aeolus` folder for then can be referenced from the `organ_config.json` (use pipe file name without the extension in the`"pipe"`attribute of the `organ_config.json`).

## MTS support
When enabled, use a MIDI Tuning Standard (MTS) master (like [MTS-ESP Mini](https://oddsound.com/mtsespmini.php)) to change the tuning.
> :point_right: Tuning change will affect newly played notes.
> All plugin instances are affected by the tuning change.

## Multibus output
When compiled with the `WITH_MULTIBUS_OUTPUT` CMake option enabled, the generated plugin will ouput to the `8` separate _monofonic_ buses. Each bus corresponds to the pipes groups placement in space according to the internal horizontal arrangement of the pipes.

In multibus configuration there is no reverb applied, and there is no spatialization performed.

> :point_right: The multibus mode is indended for the object based mixing, where you could place individual pipe groups in space yourself and apply a reverb of your preference.

Pipes are arranged starting from the lowest key from the sides (buses 0 and 7) to the center in the middle of the range (buses 3, 4), and then going back from the centre towards the sides. For the pedal pipes, they go from the outside towards the centre only.

Corresponding pipe position jumps between left and right following the keys (C will be on the left, C# on the right, D of the left, D# on the right and so on).

> :point_right: This very same pipes spatial arrangement is used in the stereo version of the plugin to perform spatialized rendering followed by a stereo convolutional reverb.

## CLAP
CLAP plugn format currently uses the [JUCE Unofficial CLAP Plugin Support](https://github.com/free-audio/clap-juce-extensions).

When compiling, make sure to pull all the submodules recursively:
```shell
git submodule update --init --recursive
```

# kmw3kx progress notes

12/17/26 - Officially cloned & have started working. Initial goal is to dig into the code, and ensure that it builds correctly. 

I was able to build it successfully. had to turn off ASIO support. It's a bit different, since it is a cmake project. 

12/18/26 - I'm in Denver for the holiday, and finally got the plan worked out w/ my professors (I received incompletes)

A lot of this is being AI-guided w/ Gemini, but my goal is to build something relatively stable & useful, and not to scope-creep or bloat; building something to keep in my compositional tool belt.

Here's what Gemini suggested I prioritize looking at:

>Since your project focuses on **host automation, MIDI stop control, state saving, and a compact UI**, you can skip the pipe DSP math (`addsynth`, `rankwave`, and convolutional reverb) for now and trace the outer JUCE shell in this order:
>
> 1. **`Resources/configs/default_organ.json` (Start here):** Shows the exact data model—how divisions, stops, couplers, MIDI channels, and the existing sequencer keyswitches (MIDI notes 22 and 23) are structured. Everything you build for dynamic parameter registration and division targeting maps directly to this.
> 2. **`CMakeLists.txt`:** Skim the target definitions and source file list to see what gets compiled into the plugin and how `Resources/` is embedded as binary data.
> 3. **`Source/PluginProcessor.h` & `.cpp`:** This is the core where most of your backend changes will live. Focus on three things:
> * Where `organ_config.json` (embedded or from `Documents/Aeolus/`) is loaded in the constructor.
> * How incoming MIDI messages (especially **CC 98** and Program Change) are parsed in `processBlock()`.
> * How stops and sequencer states are saved/restored in `getStateInformation()` and `setStateInformation()`.
>
>
> 4. **The Organ / Division State & MIDI Handling Classes:** Follow the calls from `processBlock()` (e.g., using **Go to Definition** / `F12` in VS Code) to find the exact function that flips a stop bit or state—that is where your `std::atomic<uint64_t>` bitmasks, Target Division filter, and new MIDI modes will hook in.
> 5. **`Source/PluginEditor.h` & `.cpp` (and stop/division UI components):** Look at how the UI tracks stop changes, sets window dimensions (`setSize()`), and lays out the stop buttons, so you know where to wire up `setValueNotifyingHost()` and your compact ~280×450 px `FlexBox`/`Grid` mode.

My investigations of the `organ_config.json` reveal that each stop is declared inside of each manual. This is also reminding me that this plugin is fully synthesized. I'm having a bit of trouble understanding the exact implementation--it mentions additive wavetable, but I'm still trying to wrap my head around it.

It looks like each pipe defines a midi breakpoint array, where then a db field defines how loud each harmonic is at each breakpoint, and then it interpolates between each point (I assume linearly). It looks like each stop uses a preset reference file as well. I could try and draw up an exact example from this implementation, but I think what's more useful is to just come up with my own example inspired by this. SO, let's say i'm trying to do a resynthesis of the sustain of an instrument across registers, and get a general, homogeneous sound without testing every note. I would take notes across the register, and determine the loudness of the harmonics at that note. This can then be stored as a table (or dict in python): harmonic, loudness--for as many harmonics is useful. do this twice per octave, and just draw lines between those points for each harmonic to calculate the loudnesses between measured points. 

I guess the way it does this is by defining the measured notes (in units of MIDI) as an array, and then each harmonic can be defined as an array of the same size of loudness weights for each measured note. That way, the system only has to define the harmonics useful for resynthesis and defaut the rest to zero--useful if a sound has only odd or even harmonics, for example.

Anyway, I should focus on figuring out how it handles toggling stops.

Ok! I'm a bit out of my depth, lol, but I guess this is the price of challenging myself to make something acutally useful.

Eventually, I am led to engine.cpp in the aeolus folder. Here's the cc reading and stop control functions:

```cpp
void Engine::processControlMIDIMessage(const MidiMessage& message)
{
    // @note VST3 will not pass the program change MIDI messages through.
    //       Instead program change must be handled at the processor level
    //       via the setCurrentProgram() method.

    // Here we handle the program change message nevertheless
    // in case of a non-VST3 or stand-alone plugin.
    if (message.isProgramChange()) {
        int step = message.getProgramChangeNumber();

        if (step >= 0 && step < _sequencer->getStepsCount())
            _sequencer->setStep(step);
    } else if (message.isController() && message.getControllerNumber() == CC_STOP_BUTTONS) {
        const auto value{ message.getControllerValue() };

        if ((value & 0xC8) == 0x40) {
            // 01mm0ggg
            StopControlMode mode { StopControlMode::Disabled };

            const int modeValue{ (value >> 4) & 0x03 };
            switch (modeValue) {
                case 0: mode = StopControlMode::Disabled; break;
                case 1: mode = StopControlMode::SetOff; break;
                case 2: mode = StopControlMode::SetOn; break;
                case 3: mode = StopControlMode::Toggle; break;
                default: break;
            }

            _stopControlMode = mode;
            _stopControlGroup = value & 0x07;

            if (_stopControlMode == StopControlMode::Disabled) {
                // Disable message does not require a 2nd part and can be processed immeditely.
                processStopControlMessage();

                _stopControlMode.reset();
            }
        } else if ((value & 0xE0) == 0) {
            // 000bbbbb
            if (_stopControlMode.has_value()) {
                _stopControlButton = value & 0x1F;

                processStopControlMessage();
            }
        } else {
            _stopControlMode.reset();
        }
    }
}
```


```cpp
void Engine::processStopControlMessage()
{
    if (!_stopControlMode.has_value())
        return;

    if (!juce::isPositiveAndBelow(_stopControlGroup, _divisions.size()))
        return;

    auto* division{ _divisions.getUnchecked(_stopControlGroup) };

    const auto mode{ *_stopControlMode };

    switch (mode) {
        case StopControlMode::Disabled:
            division->disableAllStops();
            break;
        case StopControlMode::SetOff:
            division->enableStop(_stopControlButton, false);
            break;
        case StopControlMode::SetOn:
            division->enableStop(_stopControlButton, true);
            break;
        case StopControlMode::Toggle:
            division->enableStop(_stopControlButton, !division->isStopEnabled(_stopControlButton));
            break;
        default:
            break;
    }
}
```

Before I try and dig into this (and ofc write in my own control expansions for this), I wanted to double-check the Musescore implementation. I'm glad I did this, because me and gemini were mistaken about a couple things: Musescore really doesn't expose very much via MIDI out to VST's; really only note on/off messages. This is a fairly big bottleneck, and is really the main implementation that is useful to me. 

This really is something that is going to need to be fixed on Musescore's end, so I want to make a quick and dirty fix that will let me get back to composing. Really, aren't they all quick and dirty?

It looks like someone has already made a musescore plugin for [keyswitch control.](https://github.com/eakwarren/KeyswitchCreator) This will allow for stop toggles to be written into a part, and the plugin will take the technique text and place a note onto a 2nd staff that the vst will accept for stop selection. 

12/19/26 - Working more on the musescore side with the keyswitch plugin. It looks like the text has to be exact for everything to work. Best way is probably making oneself a reference sheet for the syntax:
![alt text](image.png)

12/20/26 - It's been a lot of trial and error for this, but I think I've figured out how the keyswitch works the best:

- uncapitalized alphanumeric strings work the best. It doesn't appear to caps sensitive
- one staff text can contain multiple key switches:
![alt text](image-1.png) ![alt text](image-2.png) ![alt text](image-3.png) 

using + - ' seems to not work. I think it might also be best to avoid aliases just to limit the possibilities of duplicates messing up the system; it does just seem to ignore anything that isn't exactly right as described above. 

Anyways, that shows a proof of concept. I'm gonna go ahead and try to add the other manuals back in one at a time.

I used gemini to mix up the order. Since it allows for multiple commands in the same staff text, this allows me to create a complete testing environment w/out pasting in a ton of staff text:

```txt
Aeolus Manual I
cornv on diap16 off trpt4 on prin4 off
fourniv on diap8 off sesqu on fl4 off
fifteenth on harmfl8 off mixiii on twelfth off
trpt8 on cornv off diap16 on fourniv off
prin4 on trpt4 off diap8 on sesqu off fl4 on
harmfl8 on fifteenth off twelfth on mixiii off trpt8 off

Aeolus Manual II
gem8 on diap8 off nazard on crom8 off
tierce on quint8 off sifflet on prin4 off
cymbvii on chimfl8 off rohrfl4 on fifteenth off
spitzfl2 on larigot off diap8 on gem8 off quint8 on
crom8 on nazard off chimfl8 on tierce off prin4 on
sifflet off fifteenth on cymbvii off larigot on rohrfl4 off

Aeolus Manual III
vln8 on diap8 off mixv on vox8 off clar8 on
oboe8 on stoptdiap8 off prin4 on bsn16 off cel8 on
trpt4 on suab8 off fifteenth on cornop8 off fldolce4 on
diap8 on vln8 off vox8 on mixv off stoptdiap8 on
clar8 off bsn16 on oboe8 off suab8 on prin4 off
cel8 off cornop8 on trpt4 off fldolce4 off fifteenth off

Aeolus Pedal
bomb32 on diap16 off cello8 on trpt8 off
mixiv on bourd16 off prin8 on bsn16 off
tromb16 on fl8 off twelfth on fifteenth off
diap16 on bomb32 off trpt8 on cello8 off
bourd16 on mixiv off bsn16 on prin8 off
fl8 on tromb16 off fifteenth on twelfth off
```

Here's what I've ended up with for the set registry & global settings json's:

```json
{
    "Default Example": {
        "articulationKeyMap": {
            "slur": 0,
            "accent": 1,
            "staccato": 2,
            "staccatissimo": 3,
            "tenuto": 4,
            "loure": 5,
            "marcato": 6,
            "accent-staccato": 7,
            "marcato-staccato": 8,
            "marcato-tenuto": 9,
            "staccatissimo stroke": 10,
            "staccatissimo wedge": 11,
            "stress": 12,
            "tenuto-accent": 13,
            "unstress": 14,
            "open": 15,
            "muted": 16,
            "harmonic": 17,
            "up bow": 18,
            "down bow": 19,
            "soft accent": 20,
            "soft accent-staccato": 21,
            "soft accent-tenuto": 22,
            "soft accent-tenuto-staccato": 23,
            "fade in": 24,
            "fade out": 25,
            "volume swell": 26,
            "sawtooth line segment": 27,
            "wide sawtooth line segment": 28,
            "snap pizzicato": 29,
            "half-open 2": 30,
            "trill": 31,
            "trill line": 32,
            "fall": "127|36",
            "doit": "127|37",
            "plop": "127|38",
            "scoop": "127|39",
            "slide out down": "127|40",
            "slide out up": "127|41",
            "slide in above": "127|42",
            "slide in below": "127|43"
        },
        "techniqueKeyMap": {
            "arco": 108,
            "normal": 109,
            "legato": 110,
            "pizz.": 111,
            "tremolo": 112,
            "vibrato": 113,
            "col legno": 114,
            "harmonics": 115,
            "sul pont.": 116,
            "sul tasto": 117,
            "mute": 118,
            "open": 119,
            "détaché": 120,
            "martelé": 121,
            "jazz tone": 122,
            "distort": 123,
            "overdrive": 124,
            "vibrato large faster": 33,
            "vibrato large slowest": 34,
            "tremolo bar": 35
        }
    },
    "Aeolus Manual I": {
        "articulationKeyMap": {},
        "techniqueKeyMap": {
            "diap16 on": 0,
            "diap16 off": 1,
            "diap8 on": 2,
            "diap8 off": 3,
            "harmfl8 on": 4,
            "harmfl8 off": 5,
            "prin4 on": 6,
            "prin4 off": 7,
            "fl4 on": 8,
            "fl4 off": 9,
            "twelfth on": 10,
            "twelfth off": 11,
            "fifteenth on": 12,
            "fifteenth off": 13,
            "sesqu on": 14,
            "sesqu off": 15,
            "mixiii on": 16,
            "mixiii off": 17,
            "fourniv on": 18,
            "fourniv off": 19,
            "cornv on": 20,
            "cornv off": 21,
            "trpt8 on": 22,
            "trpt8 off": 23,
            "trpt4 on": 24,
            "trpt4 off": 25
        },
        "durationPolicy": "fixed",
        "techniqueAliases": {}
    },
    "Aeolus Manual II": {
        "articulationKeyMap": {},
        "techniqueKeyMap": {
            "diap8 on": 0,
            "diap8 off": 1,
            "quint8 on": 2,
            "quint8 off": 3,
            "gem8 on": 4,
            "gem8 off": 5,
            "chimfl8 on": 6,
            "chimfl8 off": 7,
            "prin4 on": 8,
            "prin4 off": 9,
            "rohrfl4 on": 10,
            "rohrfl4 off": 11,
            "nazard on": 12,
            "nazard off": 13,
            "fifteenth on": 14,
            "fifteenth off": 15,
            "spitzfl2 on": 16,
            "spitzfl2 off": 17,
            "tierce on": 18,
            "tierce off": 19,
            "larigot on": 20,
            "larigot off": 21,
            "sifflet on": 22,
            "sifflet off": 23,
            "cymbvii on": 24,
            "cymbvii off": 25,
            "crom8 on": 26,
            "crom8 off": 27
        },
        "durationPolicy": "fixed",
        "techniqueAliases": {}
    },
    "Aeolus Manual III": {
        "articulationKeyMap": {},
        "techniqueKeyMap": {
            "diap8 on": 0,
            "diap8 off": 1,
            "stoptdiap8 on": 2,
            "stoptdiap8 off": 3,
            "clar8 on": 4,
            "clar8 off": 5,
            "suab8 on": 6,
            "suab8 off": 7,
            "cel8 on": 8,
            "cel8 off": 9,
            "vln8 on": 10,
            "vln8 off": 11,
            "prin4 on": 12,
            "prin4 off": 13,
            "fldolce4 on": 14,
            "fldolce4 off": 15,
            "fifteenth on": 16,
            "fifteenth off": 17,
            "mixv on": 18,
            "mixv off": 19,
            "bsn16 on": 20,
            "bsn16 off": 21,
            "cornop8 on": 22,
            "cornop8 off": 23,
            "oboe8 on": 24,
            "oboe8 off": 25,
            "vox8 on": 26,
            "vox8 off": 27,
            "trpt4 on": 28,
            "trpt4 off": 29
        },
        "durationPolicy": "fixed",
        "techniqueAliases": {}
    },
    "Aeolus Pedal": {
        "articulationKeyMap": {},
        "techniqueKeyMap": {
            "diap16 on": 0,
            "diap16 off": 1,
            "bourd16 on": 2,
            "bourd16 off": 3,
            "prin8 on": 4,
            "prin8 off": 5,
            "cello8 on": 6,
            "cello8 off": 7,
            "fl8 on": 8,
            "fl8 off": 9,
            "twelfth on": 10,
            "twelfth off": 11,
            "fifteenth on": 12,
            "fifteenth off": 13,
            "mixiv on": 14,
            "mixiv off": 15,
            "bomb32 on": 16,
            "bomb32 off": 17,
            "tromb16 on": 18,
            "tromb16 off": 19,
            "bsn16 on": 20,
            "bsn16 off": 21,
            "trpt8 on": 22,
            "trpt8 off": 23
        },
        "durationPolicy": "fixed",
        "techniqueAliases": {}
    },
    "English Horn": {
        "articulationKeyMap": {
            "staccatissimo": 115,
            "tenuto": 116,
            "loure": 117,
            "marcato": 118,
            "accent-staccato": 119,
            "marcato-staccato": 120,
            "marcato-tenuto": 121,
            "staccatissimo stroke": 122
        },
        "techniqueKeyMap": {
            "arco": 108,
            "normal": 109,
            "legato": 110,
            "pizz.": 111,
            "tremolo": 112
        }
    }
}
```

```json
{
    "durationPolicy": "source",
    "formatKeyswitchStaff": "false",
    "techniqueAliases": {
        "legato": [
            "legato",
            "leg.",
            "slur",
            "slurred"
        ],
        "normal": [
            "normal",
            "normale",
            "norm.",
            "nor.",
            "ordinary",
            "ord.",
            "standard",
            "std."
        ],
        "con sord": [
            "con sord",
            "con sord.",
            "con sordino",
            "sord",
            "sord.",
            "with mute",
            "mute",
            "muted",
            "stopped"
        ],
        "senza sord": [
            "senza sord",
            "senza sord.",
            "senza sordino",
            "open"
        ],
        "sul pont": [
            "sul pont",
            "sul pont.",
            "sul ponticello"
        ],
        "sul tasto": [
            "sul tasto",
            "sul tast.",
            "flautando"
        ],
        "col legno": [
            "col legno",
            "col l.",
            "c.l."
        ],
        "harmonic": [
            "harmonic",
            "harm.",
            "harmonics",
            "natural harmonic",
            "artificial harmonic"
        ],
        "spiccato": [
            "spiccato",
            "spicc.",
            "spic."
        ],
        "pizz": [
            "pizz",
            "pizz.",
            "pizzicato"
        ],
        "tremolo": [
            "tremolo",
            "trem.",
            "tremolando"
        ]
    }
}
```

Note that I left the defaults in for the sake of changing as little as possible.

Now, I've started on adding in the keyswitch behavior in parallel to everything already going on. It looks like there's other keyswitch behavior already made, but it seems to be routed in the control change behavior, and won't work w/ musescores note-based keyswitches.

OK! It is working! yay!

More development could be done to add audio params for a daw, plus configurations so that the mapping for aeolus can be configured in the json (for the sake of emulating particular organs and what they have available). There's also significant latency, where the first note for a pulled stop doesn't speak. This could be easily fixed in the final render by nudging any midi note below ~30.
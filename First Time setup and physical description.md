## Out of the box experience - physical description and first-time setup

So, you just bought your GoXLR, took it out of the box, and removed the screen protectors. What now? Let's begin by plugging everything in. Following is a physical description of the unit:

### GoXLR physical description

With the sloped side of the unit containing the faders toward you, start on the back wall furthest away from you. This is where you will find all the ports. The sides have nothing on them, other than air vents. So, from the left, the connectors are:


- Power supply jack
- optical in (for connecting to a console or television)
- USB cable connector
Following these there will be a bit of empty space, followed by 4 3.5 MM jacks next to each other. These are:

  - line out,
  - Headphone out,
  - Microphone in,
  - Line-in

- And lastly, you will find the XLR input for either a dynamic or Condenser microphone.


Let's now turn our attention to the front panel. Starting from the bottom left, you will find the 4 faders, with a mute button for each directly below it. Directly to the right of the 4th mute button, you'll find a row of 3 smaller buttons. These allow you to select one of 3 banks for the sampler. Going right from those, you will find the 4 sample pads, forming a rectangle shape with a clear button in the middle. To the right of the pads, you will find 2 large buttons. The first is the cough mute, holding it down will keep the mic muted, and directly above is the censor button. Holding it down will replace the mic audio with a 1KHZ tone.

Finally, we have the effects section. Directly above the censor button you will find the master effects toggle, followed by 3 buttons above that which toggle on and off individual effects. The effects toggled depend on the preset, but generally the first cycles between a pitch shifter/gender shifter or toggles autotune, the second toggles a robot effect, while the third toggles a megaphone simulation.

Changing presets can be done with a series of 6 buttons which you will find above the 3 sample bank switching buttons after a small gap. And lastly, adjusting effects parameters can be done with 4 encoder knobs, arranged in a 2x2 group. These should be easy to find as they're the only knobs on the unit. The top left controls reverb gain, the bottom left controls delay, the bottom right controls formant shift while the top right controls pitch shift.

### GoXLR mini physical description

TODO. If you have a GoXLR Mini and would like to contribute a description, send us a pull request!

### First time setup

Following the descriptions above, plug everything in. Once you connect it to your computer, you will probably notice that for now nothing happened. The GoXLR is not plug and play, so you will need to download and install the software from the TC-helicon website. Follow the installation prompts, taking care to look for any minimised driver installation warnings that may pop up. Once the installation completes, Windows may automatically rout all audio to it, which may include your screen reader. It may be a good idea to have a braille display or external sound card on stand by so you can hear your audio. By default, the 4 faders will be configured to control the microphone volume, as well as the voice chat, game and system channels. So, if possible, rout Windows or your screen reader to one of those channels so you can control its volume while you make further configuration.

This is also when you'll probably encounter a first contact situation with the GoXLR App, which is almost completely inaccessible thanks to the Juce UI toolkit used to create it. However, dealing with dialog boxes, such as ones to install app or firmware updates, can be done easily with OCR. You'll most likely be in such a situation now, so using either NVDA or JAWS OCR allow the software to update both itself as well as the firmware of your unit. Once that's done you will probably be asked to run through a first run wizard to select your microphone type, and adjust its gain. This is not very doable with a screen reader, so we'll now do this manually.

Download both the .goxlr and .settings files from [the sample configs directory](https://github.com/zersiax/goxlr-a11y/tree/master/SampleConfigs), and copy them into %appdata%\TC-Helicon\GOXLR. You can refer to the individual sections for profiles and global settings (todo), but for now you will want to open goxlr.settings in notepad or any other plain text editor.

This file controls global settings of the unit, such as the microphone type used and its gain, as well as the parameters for the basic effects such as compression, EQ, Gate and deesser. It also includes information such as the paths where the software will look for profiles and samples, as well as whether it should check for updates.

You will almost certainly want to modify the paths in this file. You can search through the file for "yourusername" and edit them to point to where these folders are actually located on your computer (running the software for the first time should have created them.) You will also want to set the correct microphone type (search for <VALUE name="MIC_TYPE"). The value for this can be 0 for dynamic, 1 for condenser or 2 for 3.5 MM. You will then want to adjust its gain (either DYNAMIC_MIC_GAIN", CONDENSER_MIC_GAIN" or (todo, find 3.5 Gain property)). Finally, feel free to look around this file and adjust the other settings for your particular setup. If you have worked with effects like EQ, noise gate and compressions, these should be pretty self explanatory and you'll almost certainly want to adjust them to fit your setup and the style you're going for. Whenever you make a change, simply kill and reopen the GoXLR app for the new settings to be loaded.

The other file in here, is a Default profile. Profiles include settings that might be changed more often or swapped around for different situations, such as what the 4 faders are assigned to, the levels for each channel, how the audio is routed,  effect presets and so on. .goxlr files are nothing more than a zip that includes an xml file as well as some images. Using an archiving program like 7-zip or Total commander, you can simply open this file as an archive, and edit the XML in-place to customise it. The file included here tweaks the microphone headphone monitor volume slightly, as well as reassigns the 4th fader to control the headphone output volume rather than the system channel, which should give most people the best experience starting out. See the other sections of the wiki on details how to customise these profiles to your liking!





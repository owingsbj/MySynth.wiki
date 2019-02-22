Welcome to the MySynth wiki!

# Creating an Instrument

You need to subclass the [AbstractInstrument](https://github.com/owingsbj/MySynth/blob/master/src/com/gallantrealm/mysynth/AbstractInstrument.java) class and implement the methods.  The critical sound generating method is _generate_ which is used to generate the stereo samples, known as _frames_.

# Controlling the Synthesizer

To control the synthesizer, use [MySynth](https://github.com/owingsbj/MySynth/blob/master/src/com/gallantrealm/mysynth/MySynth.java) class.  First you need to create the synthesizer:

    MySynth synth = MySynth.create(context);

Next, you should provide an instance of your instrument to the synthesizer (so the synthesizer has something to play):

    Instrument instrument = new MyInstrument();
    synth.setInstrument(instrument);

Finally, you should start the synthesizer, which will cause it to start invoking your instrument's generate method to synthesize the sound:

    synth.start();

# Adding MIDI Support

MIDI support is separate from the MySynth synthesizer.  You can initialize the MIDI support by creating an instance of MySynthMidi:

    MySynthMidi midi = MySynthMidi.create(context, synth, preferAndroidMidi, new MySynthMidi.Callbacks() {
       ...
    });

An instance of MySynthMidi.Callbacks is provided to handle attach and detach of Midi devices.
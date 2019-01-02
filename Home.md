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

# Using UI Widgets

MySynth comes with a variety of widgets to help build a UI for your synthesizer.

# Using the App

If you don't want to create your own app to contain your synthesizer, you can use the MySynth app to run it.  


UISound is a widget to play background music or sound effect, general it shows as a button, clicked to play or stop background music. For sound effect, you should set it invisible at run time and disable autoplay, play it in the code.

It is a subclass of [UICheckBox](https://github.com/drawapp8/cantk/wiki/UICheckBox).

## Methods

***

* **isPlaying()** Check if the sound is playing.

* **play(force)** Play the sound, if force is false, play it only when isPlaying() return false.

* **stop()** Stop the sound.

* **pause()** Pause the sound.


## Screenshots

***

![1](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-sound.png)
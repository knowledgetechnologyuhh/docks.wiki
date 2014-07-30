# Getting started
Please clone the code to your computer.
The project can be imported to eclipse and compiled there.

If you don't want to work in the project directly but link it to your project, you have to copy the folders "tools" and "config" to your project.

A live mode and a batch mode example is contained in src/Example.java
You can start the example from within Eclipse.

The Example class contains examples for creating your custom configuration using the ConfigCreator class.
You only have to provide a list of sentences for you project. This list is used by our post-processors directly, or employed to create N-Gram models for the Sphinx-based post-processor.

Also there are examples for using
- Google's speech recognition
- Our post-processors like the Sphinx-based N-Gram or Grammar post-processor or our Wordlist and Sentencelist approaches.

One example demonstrates how to use DOCKS in live-mode, utilizing a microphone connected to your computer. Another example is processing audio containing in audio files.

If you are facing any problem, feel free to contact me:
7twiefel at informatik.uni-hamburg.de

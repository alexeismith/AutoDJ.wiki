This guide will give you a crash course in the architecture of AutoDJ.
If you haven't already, please see the [README](https://github.com/alexeismith/AutoDJ/blob/master/README.txt) to familiarise yourself with the overall project aims. For a much more detailed review of the project, please see the associated [master's thesis](https://github.com/alexeismith/AutoDJ/blob/master/Docs/Alexei%20Smith%20-%20Automating%20Music%20Performance.pdf). This is too large to view on GitHub, so it must be downloaded.

## Top-Level Classes

![TopLevelClasses.png](https://github.com/alexeismith/AutoDJ/blob/master/Docs/Images/TopLevelClasses.png)

A simplified top-level class diagram is shown above (a full class list can be found [here](https://codedocs.xyz/alexeismith/AutoDJ/annotated.html)). In a JUCE application, the first class to be instantiated is [`MainComponent`](https://github.com/alexeismith/AutoDJ/blob/master/Source/MainComponent.hpp), which owns all of the other objects. AutoDJ is based on a simplified version of the Model View Controller (MVC) architecture, where the model and views interact directly - essentially, the controller layer is part of each view.

The model is split into three areas of functionality: DJ mixing decisions, audio processing and data management. The diagram below gives a closer look at the classes that manage these activities.

![TopLevelModels.png](https://github.com/alexeismith/AutoDJ/blob/master/Docs/Images/TopLevelModels.png)

[`ArtificialDJ`](https://github.com/alexeismith/AutoDJ/blob/master/Source/ArtificialDJ.hpp) handles the choosing of tracks to play, as well the deciding when and how they should be mixed together. It has a random generator which encourages novelty in the decision making, using Gaussian-weighting to lean it towards 'sensible' decisions, where appropriate.

[`AudioProcessor`](https://github.com/alexeismith/AutoDJ/blob/master/Source/AudioProcessor.hpp) delegates most of the audio signal processing to two instances of [`TrackProcessor`](https://github.com/alexeismith/AutoDJ/blob/master/Source/TrackProcessor.hpp), which apply time-stretching, filtering and gain attenuation - the parameters of which are determined by the decisions from [`ArtificialDJ`](https://github.com/alexeismith/AutoDJ/blob/master/Source/ArtificialDJ.hpp).

Both [`ArtificialDJ`](https://github.com/alexeismith/AutoDJ/blob/master/Source/ArtificialDJ.hpp) and [`AudioProcessor`](https://github.com/alexeismith/AutoDJ/blob/master/Source/AudioProcessor.hpp) interact frequently with [`DataManager`](https://github.com/alexeismith/AutoDJ/blob/master/Source/DataManager.hpp), which handles the logistics of data storage throughout AutoDJ including track information and audio. It also owns the MIR analysis pipeline, since this primarily deals with track data.

## Data Management

[`DataManager`](https://github.com/alexeismith/AutoDJ/blob/master/Source/DataManager.hpp) owns all the track information used by [`ArtificialDJ`](https://github.com/alexeismith/AutoDJ/blob/master/Source/ArtificialDJ.hpp) and [`AudioProcessor`](https://github.com/alexeismith/AutoDJ/blob/master/Source/AudioProcessor.hpp). It has a central array to store the [`TrackInfo`](https://github.com/alexeismith/AutoDJ/blob/master/Source/TrackInfo.hpp) objects relating to every track shown in the library. Elements in this array are updated when a track is added, analysed or played by the system. 

The [`TrackInfo`](https://github.com/alexeismith/AutoDJ/blob/master/Source/TrackInfo.hpp) array is only operational during runtime; for persistent storage, [`DataManager`](https://github.com/alexeismith/AutoDJ/blob/master/Source/DataManager.hpp) uses an SQLite database. This is also updated whenever a track is added or analysed. Note that the database filename starts with a '.', which hides it from view by default on a Mac. This helps prevent the average user from being confused by its presence, or even interfering with the data inside.

While a filename is assured to be unique within a given directory, we cannot assume it always points to the same data. An audio file could have been modified or replaced since AutoDJ was last launched. If we don’t check the data inside, AutoDJ could associate old analysis results with unseen audio data, which would result in poor DJ mixing. To prevent this situation, the system stores a [hash](https://github.com/alexeismith/AutoDJ/blob/master/Source/ThirdParty/xxhash32.h) of every audio file, which represents the data in a single value. The hash value of existing track data can be compared to the data found when a directory is selected at launch. If the hashes differ, the audio file will be marked for re-analysis. 

## Threads

Several threads are present in AutoDJ, for everything from UI interaction to the generation of DJ mix ideas. The diagram below shows a summary of these, along with the primary tasks they perform.

![Threads.png](https://github.com/alexeismith/AutoDJ/blob/master/Docs/Images/Threads.png)

JUCE was originally based on the Java concurrency model, which revolves around a dispatch loop. The dispatch loop, called the UI or 'message' thread in JUCE, handles core app functions such as graphics rendering, input handling and other utility messages. JUCE provides the [`Timer`](https://docs.juce.com/master/classTimer.html) class which, when inherited, will trigger a callback function within the inheriting class at regular intervals. To keep the graphics and input pipelines running efficiently, the message thread should not be clogged with too much extra functionality to process. Hence, most other tasks are handled by the surrounding threads. For regular updates where expensive operations are carried out, JUCE’s [`HighResolutionTimer`](https://docs.juce.com/master/classHighResolutionTimer.html) can be used, which runs on its own thread.

To define a custom thread, a class can inherit from [`juce::Thread`](https://docs.juce.com/master/classThread.html). This requires that the class has a function called `run()`, which will be invoked when the thread is started. As shown in the diagram, the file parsing, audio analysis and AI DJ threads all make use of [`juce::Thread`](https://docs.juce.com/master/classThread.html). Below is the code for the Artificial DJ thread, which simply runs in a loop, generating new mixes when there is space in the mix queue. It is important for a thread to check whether it should keep running, so that other threads can terminate it if needed. Most commonly, this is the case when the user has pressed exit - the main thread must then stop all other threads running before it can close.

## The Projucer

JUCE comes with an application called the [Projucer](https://docs.juce.com/master/tutorial_new_projucer_project.html), which manages the state of the AutoDJ project. It brings together all the source code files, resources and build settings into one environment.

![ProjucerScreenshot.png](https://github.com/alexeismith/AutoDJ/blob/master/Docs/Images/Projucer%20Screenshot.png)

The Projucer automatically manages the packaging of resources - such as images - so that they are included in the application build. While this does increase the file size of the app, it ensures independence from any external files, meaning the user can run the application without an install process.

The actual programming happens in a traditional IDE of your choice. The IDE project file is _generated_ by the Projucer, which supports a number of major options including XCode, Visual Studio and Code::Blocks. In this sense, a JUCE project can be made truly platform-independent, as anyone can open a Projucer file and export it to their IDE on Mac, Windows or Linux. The IDE files are therefore excluded from version control, because only the Projucer file ([AutoDJ.jucer](https://github.com/alexeismith/AutoDJ/blob/master/AutoDJ.jucer)) is required.

If you create a new source file in your IDE, remember to add it to the Projucer project! Any changes to build settings or linker flags should be done in the _Exporters_ section of the Projucer, rather than your IDE.

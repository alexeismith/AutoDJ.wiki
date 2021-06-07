GraphComponent can be used to examine the data in an array. This can be useful when implementing new audio analysis functions, for example.
The steps below show how to graph the data of an onset strength array...

1. Enable the SHOW_GRAPH macro in MainComponent
2. Include GraphComponent.hpp in the file that handles the data to be shown
3. Ensure the graph is set to receive your intended data type (e.g. int, float, double)
4. Hand the data to the graph
5. Optionally, give the graph a title
6. View the graph! You can hover over a point to see its value

![Steps to use GraphComponent](https://github.com/alexeismith/AutoDJ/blob/master/Docs/Images/GraphComponent%20Usage.png)

You can display arrays with positive _and_ negative values, such as raw audio data:

![GraphComponent showing audio data](https://github.com/alexeismith/AutoDJ/blob/master/Docs/Images/GraphComponent%20Waveform.png)
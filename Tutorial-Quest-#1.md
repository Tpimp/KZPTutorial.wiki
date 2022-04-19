# Getting started
I already know what we are building, I know what it looks like because I planned for what it **will be** and now need to make it.

### In a single sentence our tutorial is:
```An animated clock that changes what background is displayed based on the time of day.```

Another clock? Yeah, but this clock will teach you the basic building blocks that lead to much cooler projects!

## Big concepts covered in tutorial #1
* Basic [Qml Types](https://doc.qt.io/qt-5/qmltypes.html) ([Item](https://doc.qt.io/qt-5/qml-qtquick-item.html), AnimatedImage)
* Basic [Qml item Attributes](https://doc.qt.io/qt-5/qtqml-syntax-objectattributes.html) (reading and setting)
* Basic integration of [AppController](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/KZP-Reference-Items#appcontroller) and a [signal handler](https://doc.qt.io/qt-5/signalsandslots.html)
* Basic [State](https://doc.qt.io/qt-5/qml-qtquick-state.html) management and transition
* Integration of custom Qml objects

## Summary
The [**Clock example**](https://github.com/ProtozeFOSS/KrakenZPlayground/tree/main/examples/Clock) that you previously [downloaded and installed](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Installing-Examples) will be placed over an animated background. The clock is an embedded/child Qml object to the **scene**. This [Qml Scene](https://doc.qt.io/qt-5/qtquick-visualcanvas-scenegraph.html) is your application's _world_. The _Animated Image_ is a child of the scene as well. Using the [AnimatedImage](https://doc.qt.io/qt-5/qml-qtquick-animatedimage.html) item we will show one of 2 animated backgrounds. The backgrounds could be whatever your imagination leads to but will simply be GIF animations playing on repeat for this tutorial. To spice things up we will add a transition between the two [states](https://doc.qt.io/qt-5/qml-qtquick-state.html).

## Lets begin
Open the previously downloaded or cloned [KZPBase](https://github.com/ProtozeFOSS/KZPBase) in your text editor (seen using Qt Creator below). Use the Kraken Z Playground application to ``` Set Qml ``` to the **KZPBase** _main.qml_.
![image](https://user-images.githubusercontent.com/2994631/163320771-db004740-37ee-4382-935b-28f5af47fbfb.png)

``` Create our tutorial Qml root item.```
1. Create a file in the _KZPBase/project/_ directory called **tutorial.qml**
2. In the file 

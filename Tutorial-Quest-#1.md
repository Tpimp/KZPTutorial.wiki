# Let there be time, I beg of ya
![image](https://user-images.githubusercontent.com/2994631/164102980-7ef9df38-ff55-4828-9319-32b97c7eed15.png)

The world (some small portion of it) demanded a clock! Set forth on to your first quest -

### Can you build me a clock?:
Another clock? Yeah, but this clock will teach you the basic building blocks that lead to much cooler projects!

```An animated clock that changes what background is displayed based on the time of day.```
## Big concepts covered in this tutorial
* Basic [Qml Types](https://doc.qt.io/qt-5/qmltypes.html) ( [Item](https://doc.qt.io/qt-5/qml-qtquick-item.html), [AnimatedImage](https://doc.qt.io/qt-5/qml-qtquick-animatedimage.html) )
* Basic [Qml item Attributes](https://doc.qt.io/qt-5/qtqml-syntax-objectattributes.html)
* Basic integration of [AppController](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/KZP-Reference-Items#appcontroller) and a [signal handler](https://doc.qt.io/qt-5/signalsandslots.html)
* Basic [State](https://doc.qt.io/qt-5/qml-qtquick-state.html) management and transition
* Integration of custom [a Qml object](https://github.com/ProtozeFOSS/KrakenZPlayground/tree/main/examples/Clock)

## Summary
The [**Clock example**](https://github.com/ProtozeFOSS/KrakenZPlayground/tree/main/examples/Clock) that you previously [downloaded and installed](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Installing-Examples) will be placed over an animated background. The clock is an embedded/child Qml object to the **scene**. This [Qml Scene](https://doc.qt.io/qt-5/qtquick-visualcanvas-scenegraph.html) is your application's _world_. The _Animated Image_ is a child of the scene as well. Using the [AnimatedImage](https://doc.qt.io/qt-5/qml-qtquick-animatedimage.html) item we will show one of 2 animated backgrounds. The backgrounds could be whatever your imagination leads to but will simply be GIF animations playing on repeat for this tutorial. To spice things up we will add a transition between the two [states](https://doc.qt.io/qt-5/qml-qtquick-state.html).

## Lets begin
Open the previously downloaded or cloned [KZPBase](https://github.com/ProtozeFOSS/KZPBase) in your text editor (seen using Qt Creator below). Use the Kraken Z Playground application to ``` Set Qml ``` to the **KZPBase** _main.qml_.
![image](https://user-images.githubusercontent.com/2994631/163320771-db004740-37ee-4382-935b-28f5af47fbfb.png)

### ``` Create our tutorial Qml root item.```
1. Create your own directory in the top project directory KZPBase/_yourproject_
2. In that directory create a Qml file (its just a text file ending with .qml) and name it what you want (tutorial.qml is used in the images).
3. Add a root Item
```js
import QtQuick 2.15
Item {
    id:rootItem
    anchors.fill: parent
}
```
### ``` Add our animated image background.```
1. Add an [AnimatedImage](https://doc.qt.io/qt-5/qml-qtquick-animatedimage.html) item and set the ```source``` attribute to the bunny gamer asset
```js
import QtQuick 2.15
Item {
    id:rootItem
    anchors.fill: parent
    AnimatedImage{
        anchors.fill: parent
        source:"gamer_bunny.gif"
        speed:.8
    }
}
```
2. Save your file and use Kraken Z Playground to try it out. Use ```Set Qml``` and select your file.
![image](https://user-images.githubusercontent.com/2994631/164104061-bfeefd0c-3c28-4de3-bdb9-d4e9e6152c60.png)

**Oh no! Something went wrong!** In this case it is a missing image file. But I should let you know this [guide exists](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Understanding-Qml-Errors) to help understand errors you might encounter as you build.

3. To fix the problem above download the [bunny](https://github.com/Tpimp/KZPTutorial/raw/main/KZPTutorial/gamer_bunny.gif) and [penguin](https://github.com/Tpimp/KZPTutorial/raw/main/KZPTutorial/game_penguin.gif) assets and include them in the project directory.
   *  **Or find your own animations** 🧐
4. Now use the "Reload" button in KZP to reload your program.

![Bunny_working](https://user-images.githubusercontent.com/2994631/164105357-068dfa26-3a9b-478e-8f54-32d2f7a4e610.gif)

### ``` Adding a custom Qml Item (clock)```
```js
import QtQuick 2.15
import "../../Clock/" as Wall
Item {
    id:rootItem
    anchors.fill: parent
    AnimatedImage{
        anchors.fill: parent
        source:"gamer_bunny.gif"
        speed:.8
    }
    Wall.Clock{
        rootItem.height:90
        rootItem.width:90
        anchors{
            top:parent.top
            left:parent.left
            margins:80
        }
    }
}
```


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
* Basic [State](https://doc.qt.io/qt-5/qml-qtquick-state.html) management
* Basic [Behaviors](https://doc.qt.io/qt-5/qml-qtquick-behavior.html) 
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
### 1. Add an [AnimatedImage](https://doc.qt.io/qt-5/qml-qtquick-animatedimage.html) item and set the ```source``` attribute to the bunny gamer asset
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
### 2. Save your file and use Kraken Z Playground to try it out. Use ```Set Qml``` and select your file.
![image](https://user-images.githubusercontent.com/2994631/164104061-bfeefd0c-3c28-4de3-bdb9-d4e9e6152c60.png)

**Oh no! Something went wrong!** In this case it is a missing image file. But I should let you know this [guide exists](https://github.com/ProtozeFOSS/KrakenZPlayground/wiki/Understanding-Qml-Errors) to help understand errors you might encounter as you build.

### 3. To fix the problem above download the [bunny](https://github.com/Tpimp/KZPTutorial/raw/main/KZPTutorial/gamer_bunny.gif) and [penguin](https://github.com/Tpimp/KZPTutorial/raw/main/KZPTutorial/game_penguin.gif) assets and include them in the project directory.
   *  **Or find your own animations** 🧐
### 4. Now use the "Reload" button in KZP to reload your program.

![Bunny_working](https://user-images.githubusercontent.com/2994631/164105357-068dfa26-3a9b-478e-8f54-32d2f7a4e610.gif)

### ``` Adding a custom Qml Item (clock)```
### 1. Add an import path pointing to Clock example. 
```js
import "../../Clock/" as Wall
```
  ### My Directory structure
       * examples/
           * Clock/Clock.qml
           * KZPTutorial(Git Directory)/KZPTutorial/tutorial.qml
### 2. Then add the Clock object, referring to it in the namespace the code was imported with ``` Wall ```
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
### 3. Using anchors and the rootItem alias defined in Clock.qml, align and size the Clock to fit our scene.

![bunny_w_clock](https://user-images.githubusercontent.com/2994631/165152298-d51702ae-06f6-4e75-a7f1-85ced45836a8.gif)

Well that was easy enough! Better yet, you can change the size and position of the embedded clock item. Because internally the clock item uses width and height to scale it's own children items, the whole item scales evenly. This wall clock **could be any qml** item.
Just create a Qml file (ItemName.qml) and then include the file folder path. The object will be available using the name of the file.

### ``` Introduction to States ``` [Qt5 QtQuick States](https://doc.qt.io/qt-5/qml-qtquick-state.html)
Our state requirements are quite simple
* **bunny** state
* **penguin** state

You are looking at the bunny state in the GIFs above.

```js
state:"" // unnamed, bunny state
states:[
    State {
        extend:"" // start with bunny state
        name:"penguin" // used to set the state, rootItem.state = "penguin"
    }
]
```
Now we need to codify our changes. This is a good time to stop and talk about design.
My design for this tutorial was intended to be simple. But not as simple as changing the existing animated image source to penguin.
Instead, we will animate a transition from each state using behaviors. When the clock moves instead of appearing one frame later in the new position,
it will animate into place. In a similar manner, the animations will fade into each other.

### 1. Animating the clock movement
To animate the clock, we will add [behaviors](https://doc.qt.io/qt-5/qml-qtquick-behavior.html) to the **x**, **y**, **rootItem.width**, **rootItem.height** properties.

```js
 Wall.Clock{
        id:clock
        rootItem.height:90 // initialized values
        rootItem.width:90
        x: 84
        y: 70
        Behavior on rootItem.height {
            NumberAnimation{duration:1500} // Qml Number Animation
        }
        Behavior on rootItem.width {
            NumberAnimation{duration:1500}
        }
        Behavior on x {
            NumberAnimation {duration:2000}
        }
        Behavior on y {
            NumberAnimation {duration:2000}
        }
    }
```
Now when the clock's properties are changed via code in our [PropertyChanges](https://doc.qt.io/qt-5/qml-qtquick-propertychanges.html) qml declaration, the changes will animate over a duration.
### 2. Fade the background animations into each other 
Using the opacity property and the same Behavior and [NumberAnimation](https://doc.qt.io/qt-5/qml-qtquick-numberanimation.html) objects, fade the two elements over a duration
```js
    AnimatedImage{
        id: penguin
        anchors.fill: parent
        source:"game_penguin.gif"
        speed:.8
        opacity:0
        Behavior on opacity {
            NumberAnimation{duration:2500}
        }
    }
    AnimatedImage{
        id:bunny
        anchors.fill: parent
        source:"gamer_bunny.gif"
        speed:.8
        opacity:1
        Behavior on opacity {
            NumberAnimation{duration:2500}
        }
    }
```
At this point if you save and reload in KZP, nothing will look to have changed. We will now add the state logic to define how each state will look.
### 3. Adding the state definitions
Our state definitions have grown to include PropertyChanges. Now animating from bunny to penguin and similarly from penguin to bunny, will happen automatically on the change of the rootItems state property.
```js
states:[
        State{
            extend:""
            name:"bunny"
            PropertyChanges{
                target:penguin
                opacity:0
            }
            PropertyChanges{
                target:bunny
                opacity:1
            }
            PropertyChanges{
                target:clock
                x:84
                y:70
                rootItem.height:90
                rootItem.width:90
            }
        },
        State {
            extend:"" // start with bunny state
            name:"penguin" // used to set the state, rootItem.state = "penguin"
            PropertyChanges{
                target:penguin
                opacity:1
            }
            PropertyChanges{
                target:bunny
                opacity:0
            }
            PropertyChanges{
                target:clock
                x:220
                y:76
                rootItem.height:140
                rootItem.width:140
            }
        }
    ]
```
### 4. Adding interaction with the AppController
We could add a handler method to the Clock.onMinuteChanged signal to transition our state, but it is more likely you will want to handle the onDraw signal from AppController. This allows you to adjust your animations/changes dynamically based on the draw rate. When a user changes the frame delay in KZP the rate onDraw is called will match it.

```js
    Connections{
        target: AppController
        function onDraw(){
            rootItem.state = clock.minutes % 2 == 0 ? "bunny":"penguin"
        }
    }
```

![bunny_to_penguin](https://user-images.githubusercontent.com/2994631/165187410-aca18214-4d7b-445f-9c69-12c248497eea.gif)
![penguin_to_bunny](https://user-images.githubusercontent.com/2994631/165187648-e6570088-050c-45b9-9928-f0c8d7b92350.gif)

That is the basics of your first Kraken Z Prog! Try something of your own, change the background of the clock to a smiley face or add a digital one. 
You can find the [complete example source code](https://github.com/Tpimp/KZPTutorial/blob/main/KZPTutorial/tutorial.qml)




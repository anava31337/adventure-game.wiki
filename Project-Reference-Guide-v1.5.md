![Project Reference Guide v1.1](https://www.dropbox.com/s/8gaqs5lsl30318s/Screen%20Shot%202023-05-22%20at%209.11.10%20PM%20%40%20300ppi.png?raw=1)

<!---
# Contents
## [Getting Started](#1-getting-started)
### [Working in Unity](#1a-working-in-unity)
- [Navigating the Interface](#1a-navigating-the-interface)
- [Scene](#1a-scene)
- [Hierarchy](#1a-hierarchy)
- [Project](#1a-project)
- [Game](#1a-game)
- [Inspector](#1a-inspector)
- [Components](#1a-components)
- [Project Structure](#1a-project-structure)
- [Adding Assets](#1a-adding-assets)
- [Adding New GameObject(s)](#1a-adding-new-gameobjects)
- [Sprite Editor](#1a-sprite-editor)
- [Creating Prefabs](#1a-creating-prefabs)

### [Working with Animations](#1b-working-with-animations)
- [Adding an Animation Controller to a GameObject](#1b-adding-an-animation-controller-to-a-gameobject)
- [Adding an Animation Layer](#1b-adding-an-animation-layer)
- [Adding Animation Parameters to an Animation Controller](#1b-adding-animation-parameters-to-an-animation-controller)
- [Animations](#1b-animations)
- [Attaching Animations to GameObject(s)](#1b-attaching-animations-to-gameobjects)
- [Creating Animation Transitions](#1b-creating-animation-transitions)

## [Creating & Editing Maps](#2-creating-&-editing-maps)
### [Tiles](#2a-tiles)
- [Adding a New Tileset in Unity](#2a-adding-a-new-tileset-in-unity)
- [Adding a New Tileset in Tiled](#2a-adding-a-new-tileset-in-tiled)
- [Placing Tiles in Tiled](#2a-placing-tiles-in-tiled)
- [Flipping/Rotating Tiles in Tiled](#2a-flipping+rotating-tiles-in-tiled)
- [Adding Tile Animations in Tiled](#2a-adding-tile-animations-in-tiled)

### [Objects](#2b-objects)
- [Adding New Objects in Unity](#2b-adding-new-objects-in-unity)
- [Adding an “Object” Set in Tiled](#2b-adding-an-object-set-in-tiled)
- [Placing Objects in Tiled](#2b-placing-objects-in-tiled)
- [Flipping/Rotating Objects in Tiled](#2b-flipping+rotating-objects-in-tiled)

### [Layer Properties](#2c-layer-properties)
- [Layer Opacity and Color Tint in Tiled](#2c-layer-opacity-and-color-tint-in-tiled)
- [Parallax Scrolling in Tiled](#2c-parallax-scrolling-in-tiled)
- [Other Layer Properties in Tiled](#2c-other-layer-properties-in-tiled)

### [Map Properties](#2d-map-properties)
- [Map Properties](#2d1-map-properties)

## [Creating A Game Build](#3-creating-a-game-build)

## [Glossary](#_glossary)
-->

# <a name="1-getting-started"></a> Getting Started

## <a name="1a-useful-links"></a> Useful Links
- [Tiled Map Editor Documentation](https://doc.mapeditor.org/en/stable/)
- [Unity 2019.4 User Manual](https://docs.unity3d.com/2019.4/Documentation/Manual/index.html)
- [Unity 2019.4 Scripting API](https://docs.unity3d.com/2019.4/Documentation/ScriptReference/index.html)

## <a name="1a-working-in-unity"></a> Working in Unity
### <a name="1a-navigating-the-interface"></a> Navigating the Interface
Let's start by familiarizing ourselves with Unity’s interface. [Fig 1.1](#Fig1.1) below is a screenshot of a [_**Scene**_](#_glossary-s-scene) in Unity named ‘TEST‘, along with various labeled elements.

<a name="Fig1.1"></a>
![Image](https://www.dropbox.com/scl/fi/x62b5g25dnwemvdcirrxl/ProjectReferenceGuide-v2-Fig1.1-Screen-Shot-2022-08-02-at-10.09.01-PM.png?rlkey=sgwua6uzs4g9z8m3eq8webo2k&raw=1)
_<p align="center">Fig 1.1 - Interface Navigation</p>_

These are the most basic and important elements of navigating the Unity interface. Almost everything involved in making a game in Unity takes places in one of these windows/tabs. Click on the links below to navigate to/learn more about the corresponding sections:
- [Scene](#1a-scene)
- [Hierarchy](#1a-hierarchy)
- [Project](#1a-project)
- [Game](#1a-game)
- [Inspector](#1a-inspector)
- [Components](#1a-components)
- [Status Bar](#1a-status-bar)
- [Animator](#1b-animator)
- [Animation](#1b-animation)

### <a name="1a-scene"></a> Scene
[_**Scene**_](#_glossary-s-scene) view is where we can move and manipulate [_**GameObject(s)**_](#_glossary-g-gameobject) in the physical space of the ‘game world’. Almost everything in Unity is considered a [_**GameObject**_](#_glossary-g-gameobject). If it’s in the game, chances are it is derived from a [_**GameObject**_](#_glossary-g-gameobject). They are essentially the building blocks of making games in Unity. A [_**Prefab(s)**_](#_glossary-p-prefab) is very similar, except that it has been predefined by the user to always behave in a specific way or perform a specific function. [_**GameObject(s)**_](#_glossary-g-gameobject) and [_**Prefab(s)**_](#_glossary-p-prefab) can be dragged and dropped from the [_**Project**_](#1a-project) tab directly into the [_**Scene**_](#_glossary-s-scene) view/game world.

### <a name="1a-hierarchy"></a> Hierarchy
A list of all the [_**GameObject(s)**_](#_glossary-g-gameobject) in the current [_**Scene**_](#_glossary-s-scene) is displayed here in a list format. This is almost the same as the [_**Scene**_](#_glossary-s-scene) view in the sense that [_**GameObject(s)**_](#_glossary-g-gameobject) can be placed here directly from the [_**Project**_](#1a-project) tab, yet it can be easier to find and select specific [_**GameObject(s)**_](#_glossary-g-gameobject) here due to the list format, particularly if you know the name of the [_**GameObject**_](#_glossary-g-gameobject) in a [_**Scene**_](#_glossary-s-scene) where there may be hundreds or even thousands of [_**GameObject(s)**_](#_glossary-g-gameobject).

### <a name="1a-project"></a> Project
This is where we navigate to the location of the files used in the project and add new art and other assets to the project. Notice that this is displayed in both in List format, on the left portion of the tab (for folder navigation only, not for selecting or adding new files), and Icon format in the right portion of the tab (for dragging and dropping assets, examining details of selected assets, etc.,). 

Assets such as art and music or sound effect files can be added to the project by dragging/dropping from a file navigation application such as Windows Explorer or Finder (if using Mac OS) into the [_**Project**_](#1a-project) tab. Add new assets ([_**GameObject(s)**_](#_glossary-g-gameobject), [_**Prefab(s)**_](#_glossary-p-prefab), etc.,) to the current [_**Scene**_](#_glossary-s-scene) by dragging from this right area and moving them to either the [_**Hierarchy**_](#1a-hierarchy) tab, or to the [_**Scene**_](#_glossary-s-scene) view tab directly. _Note that Music/Sound Effect assets can NOT be dragged/dropped into the [_**Scene**_](#_glossary-s-scene) directly like this, and we won't usually drag sprites in their raw form into the [_**Scene**_](#_glossary-s-scene) directly either unless we are working on creating a new [_**Prefab**_](#_glossary-p-prefab). See more on this in the [Adding New GameObject(s)](#1a-adding-new-gameobjects) section._

### <a name="1a-game"></a> Game
This is where we can see a preview of the game, approximately as the player should see it. Some things (such as UI elements, because they are based on screen position and may be too large to fit within this window) may look strange here, and resolution can be a bit distorted based on how big the window and the application itself are scaled in your OS. In other words, this view likely won’t be pixel perfect, and may even play worse in terms of performance and quality than if you were to create an actual build, (which we will go over later) but it is sufficient for most general testing purposes. Game view can also be set to ‘Maximize on Play‘ with the click of a button just under the Game tab to the right indicated in [Fig 1.2](#Fig1.2) below, though even when maximized resolution will still be distorted based on window size. 

<a name="Fig1.2"></a>
![Image](https://www.dropbox.com/scl/fi/bvth3imounvybya1oxrvu/ProjectReferenceGuide-v2-Fig1.2-Screen-Shot-2022-08-06-at-12.56.05-PM.png?rlkey=0l60ph6lq9r0ow7mfmcrfmxhg&raw=1)
_<p align="center">Fig 1.2 - Maximize on Play</p>_

### <a name="1a-inspector"></a> Inspector
Here we can inspect information of specific [_**GameObject(s)**_](#_glossary-g-gameobject) and other assets by selecting them in the current [_**Scene**_](#_glossary-s-scene) or [_**Hierarchy**_](#1a-hierarchy) tab, or also by selecting them within the [_**Project**_](#1a-project) tab. This is also where we attach new [_**Component(s)**_](#_glossary-c-component) to [_**GameObject(s)**_](#_glossary-g-gameobject), and by doing so, add new functionality to them. All of the [_**Component(s)**_](#_glossary-c-component) (and by extension, any public or ‘serialized’ variables) attached to a given [_**GameObject**_](#_glossary-g-gameobject) can be viewed and altered here.

### <a name="1a-components"></a> Components
Looking back at [Fig 1.1](#Fig1.1), we can see the ‘Player’ [_**Prefab(s)**_](#_glossary-p-prefab) is selected in the [_**Hierarchy**_](#1a-hierarchy) tab, and in the [_**Inspector**_](#1a-inspector), we can see the Transform, SpriteRenderer, Animator and RigidBody [_**Components**_](#_glossary-c-component) that are attached to the ‘Player’. Each of these [_**Components**_](#_glossary-c-component) has different variables, which can be altered to change the behavior of the [_**GameObject**_](#_glossary-g-gameobject) they are attached to in some way. 

For example, the Transform [_**Component**_](#_glossary-c-component) has X/Y/Z variables for each Position, Rotation and Scale, which as you may already be aware or have guessed, are used to define the position, rotation and scale of the selected [_**GameObject**_](#_glossary-g-gameobject) in the Game World. The Transform [_**Component**_](#_glossary-c-component) is automatically attached to all [_**GameObjects**_](#_glossary-g-gameobject) by default and cannot be deleted or removed, but other [_**Components**_](#_glossary-c-component) can be added or removed as needed for functionality. Any scripts that are custom written for the project are also attached just like [_**Components**_](#_glossary-c-component).

### <a name="1a-project-structure"></a> Project Structure
Not a Unity specific term, but one we will use to describe the structure of folder/file organization for the project. Project file structure may evolve over time and if it can be improved upon for the sake of organization, ease of use or practicality, should be, but for now the overall structure should be fairly adequate for keeping track of where things should go. It may be a good idea to familiarize yourself with where particular assets (art, music, sounds, [_**Prefab(s)**_](#_glossary-p-prefab), etc.,) are kept, as well as the overall file structure in general.

### <a name="1a-adding-assets"></a> Adding Assets
Adding and keeping art, music, sound effects, map files, etc., organized should be fairly straightforward. As stated previously, Assets can be added directly to the project by dragging/dropping from a file navigation application such as Windows Explorer or Finder (if using Mac OS) into the [_**Project**_](#1a-project) tab. Each type of Asset has a specific folder that it should be kept in. All of the Art assets, such as character sprite sheets or [_**Tilesets**_](#_glossary-t-tileset) are stored under the 
‘...Assets/Resources/Art’ folder, as highlighted in the [Fig 1.3](#Fig1.3) below, each with their own appropriate folders.

<a name="Fig1.3"></a>
![Image](https://www.dropbox.com/scl/fi/mit9srdbbrvme7hue2moc/ProjectReferenceGuide-v2-Fig1.3-Screen-Shot-2022-08-06-at-2.37.26-PM.png?rlkey=yol2hrodrm1gnhscci9aelcxe&raw=1)
_<p align="center">Fig 1.3 - Adding Art Assets to Project</p>_

The arrow to the left of the folder icon can be used to expand or collapse each set of folders/subfolder(s). You will notice there are many subfolders in the Art resources folder such as Animations, Animation Controllers, Debug, Effects, Items, NPCs, etc.,. Each of these folders are pretty self-explanatory except for a few. You would put art for the Player character in the ‘Assets/Resources/Art/Player’ folder, art for the NPCs and enemies in their respective ‘Enemies’, and ‘NPCs’ folders, etc., It is also important to note that the ‘Assets/Resources/Art‘ folder structure and the ‘Assets/Resources/Prefabs‘ folder structure are very similar, though serve different purposes. It is important to make sure we are placing art into the ‘Resources/Art‘ folder, and not the ‘Resources/Prefabs’ folder.

[_**Tilesets**_](#_glossary-t-tileset) as of right now have three subfolders into which they are divided, ‘Overworld‘, ‘Dungeons’ and ‘Towns’, but we could further subdivide those into different categories later if desired, this just seemed like a basic way to organize different types of locations the player may encounter.

### <a name="1a-adding-new-gameobjects"></a> Adding New GameObject(s)
Most of the time, when we are creating new [_**GameObject(s)**_](#_glossary-g-gameobject) (or [_**Prefab(s)**_](#_glossary-p-prefab)) it is generally because we are adding a sprite into the game to create some sort of visual element that may or may not interact with the Game World in some way. This process is pretty simple, as we can directly drag and drop any given sprite directly from the Art folder it is contained in, into the [_**Hierarchy**_](#1a-hierarchy) or [_**Scene**_](#_glossary-s-scene) view, which will automatically attach that sprite to a new [_**GameObject**_](#_glossary-g-gameobject) with a Sprite Renderer (and Transform) [_**Component**_](#_glossary-c-component) and place in it the Game World via the [_**Scene**_](#_glossary-s-scene) view or [_**Hierarchy**_](#1a-hierarchy) tab.
If we are using art which contains multiple sprites in a single file, such as sprite sheets for characters, or [_**Tilesets**_](#_glossary-t-tileset) for tiles, we must first let Unity know that the artwork contains multiple sprites and we must then slice the art into different ‘cells’ using the Sprite Editor. 

To do this we must access the Sprite Editor window, and first select the art file (the actual .png file, not the GameObject/Prefab) in the [_**Project**_](#1a-project) tab, and then view the Import Settings of the art asset in the [_**Inspector**_](#1a-inspector) tab. Within the [_**Inspector**_](#1a-inspector) tab will be a ‘Sprite Editor‘ button which will open the Sprite Editor.
Alternatively, you can use the Unity toolbar at the top of the Unity application and navigate to Window/2D/Sprite Editor, though you must still first select the artwork you want to edit via the [_**Project**_](#1a-project) tab in order to open that art in the Sprite Editor.

### <a name="1a-sprite-editor"></a> Sprite Editor
Using the Sprite Editor, we can split a single .png sprite sheet file into a multi-cell or multi-framed art asset, allowing us to then make tiles or animations from that art. There are different ways in which we can split or slice artwork, which way we do so depends on what kind of art we are working with and what we intend to do with it. We will go over this process in further detail later on.

### <a name="1a-creating-prefabs"></a> Creating Prefabs
We have learned how we can create [_**GameObject(s)**_](#_glossary-g-gameobject) from art files and how to work with them a bit, and we have talked about [_**Prefab(s)**_](#_glossary-p-prefab) but what exactly is a [_**Prefab**_](#_glossary-p-prefab)? Simply stated it is a predefined [_**GameObject**_](#_glossary-g-gameobject). We will mostly use them for things that the player interacts with, including doors, Items, NPCs, Enemies, etc.,. but we will also create [_**Prefab(s)**_](#_glossary-p-prefab) for Objects, which in this sense means any non-tile artwork that is used for making Tiled maps but isn't strictly limited to being placed on specific tile nodes.

For example, if we were to create an Item such as an Apple and we want to add some code to heal the player whenever they pick one up in the world, it is useful to make a [_**Prefab(s)**_](#_glossary-p-prefab) which always has the predefined behavior of an Apple. Basically it serves as the template or blueprint from which we will use to generate all Apples into the game world.

To make that example a bit more concrete, let’s imagine how we would create that Apple “template” or [_**Prefab**_](#_glossary-p-prefab). First, we would need the art for the Apple obviously. Then, we would add that art into the project via the appropriate Art folder. In this case, perhaps the ‘...Assets/Resources/Art/Items/Power Ups’ folder would be a good location to place to drop this type of art. After that, we can grab it from the folder we just placed in, drag and drop it into the [_**Hierarchy**_](#1a-hierarchy) tab, and we can see that we now have a visual representation of our Apple in the game world, and have created a [_**GameObject**_](#_glossary-g-gameobject) of an Apple by doing this. Which is great, but what about the behavior of an Apple? Well, if we want our character or other objects in the world to “collide“ with the Apple, then we will also want to add a [_**Component**_](#_glossary-c-component) called a BoxCollider2D. 

We can add this [_**Component**_](#_glossary-c-component) by selecting the Apple in the [_**Hierarchy**_](#1a-hierarchy) tab, viewing the [_**Components**_](#_glossary-c-component) attached to the Apple in the [_**Inspector**_](#1a-inspector) tab, and then at the bottom of the [_**Inspector**_](#1a-inspector) tab, there is a button labeled ‘Add Component’ which we can click to bring up a pop up menu. In this pop up menu, we can actually do a search for the component we are looking for if we know the name of the [_**Component**_](#_glossary-c-component) (BoxCollider2D, in this case) or we can browse through different categories of [_**Components**_](#_glossary-c-component), most of which come with Unity. This is also where any Scripts or code that are custom written for our game can be attached to different [_**GameObject(s)**_](#_glossary-g-gameobject) as well.

Speaking of code that is written specifically for the project, there would also likely be another script called ‘Apple’ that would be attached to this ‘Apple’ [_**GameObject**_](#_glossary-g-gameobject) in order to make it behave like we want the apple to behave for our purposes. For example, if we want it to heal the hero’s HP or perhaps we want the apple to be able to fall from a tree and disappear if the player doesn’t grab the apple within 30 seconds, or something to that effect. We would first have to write the code in order to actually make the apple disappear or to heal the player or whatever we want the apple to do, and then add or attach that code to the ‘Apple’ [_**GameObject**_](#_glossary-g-gameobject) the same way we would add a [_**Component**_](#_glossary-c-component).

So, now we have our 'Apple' set exactly the way that we want all the apples in the game to behave. We can now make a [_**Prefab(s)**_](#_glossary-p-prefab) from it, so that when we generate our apples from the code that loads the game maps, and by extension the items and characters that inhabit the world, all the apples generated from that code will load an exact copy of this apple template or [_**Prefab**_](#_glossary-p-prefab). All we have to do to create a [_**Prefab**_](#_glossary-p-prefab), is to drag this ‘Apple’ [_**GameObject**_](#_glossary-g-gameobject) we have edited over from the [_**Hierarchy**_](#1a-hierarchy) tab into the [_**Project**_](#1a-project) tab in the appropriate ‘...Assets/Resources/Prefabs’ folder. This is why the ‘...Assets/Resources/Art’ folder and the ‘...Assets/Resources/Prefabs’ folder are structured almost identically, because in Tiled we refer to the location of the actual art file to generate the Tiled map, but in Unity we load any ‘Objects’ as [_**Prefab(s)**_](#_glossary-p-prefab), so it is fairly simple to tell Unity where the [_**Prefab(s)**_](#_glossary-p-prefab) is located based on Tiled map data and the location of the art that Tiled is referring to.

## <a name="1b-working-with-animations"></a> Working with Animations in Unity
Creating [_**Animations**_](#_glossary-a-animation) that can be used in-game is a bit of a tedious process but it is important to understand, though we will rarely ever actually animate a [_**GameObject**_](#_glossary-g-gameobject) from scratch. Most of the elements in the game that require [_**Animation**_](#_glossary-a-animation) are characters; NPCs, Enemies, etc.,. As such, once we have our Player character fully animated, we will use them as the base template for all other humanoid character too, though some might require additional animation work on a case by case basis as well.

### <a name="1b-animator"></a> Animator
Before we can begin to actually animate anything though, first the [_**GameObject**_](#_glossary-g-gameobject) we want to animate must have an an ‘[_**Animator**_](#1b-animator)' [_**Component**_](#_glossary-c-component) attached to that [_**GameObject**_](#_glossary-g-gameobject). To do this, ensure the [_**GameObject**_](#_glossary-g-gameobject) we want to animate is selected, then in the [_**Inspector**_](#1a-inspector) tab, click on the 'Add Component' button and start typing 'Animator' into the search bar and then select it by clicking on it.

### <a name="1b-adding-an-animation-controller-to-a-gameobject"></a> Adding an Animation Controller to a GameObject
The ‘[_**Animator**_](#1b-animator)’ [_**Component**_](#_glossary-c-component) must also have a corresponding ‘Animation Controller’ to reference. In order to do this, we must first create an Animation Controller for the [_**GameObject**_](#_glossary-g-gameobject). Navigate to the ‘Assets/Resources/Art/Animation Controllers’ folder in the [_**Project**_](#1a-project) tab. To create an Animation Controller for an NPC character, let's navigate to the ‘Assets/Resources/Art/Animation Controllers/NPC’ subfolder as well. We can go ahead and right click anywhere in the empty space of the right area of the [_**Project**_](#1a-project) tab and select ‘Create>Animation Controller’ as seen in Fig below, and go ahead and name the Animation Controller we just created ‘NPC001’. Note that each character or thing we wish to animate will require its own Animation Controller in order to have unique animations.

//Add Fig here showing Creation of Animation Controller

Now that we have an Animation Controller created for our NPC character, we can go ahead and attach it to a [_**GameObject**_](#_glossary-g-gameobject) by selecting the [_**GameObject**_](#_glossary-g-gameobject) in the [_**Hierarchy**_](#1a-hierarchy) tab or [_**Scene**_](#_glossary-s-scene) view, then dragging the ‘NPC001’ Animation Controller we just created into the [_**Inspector**_](#1a-inspector) tab where the [_**Components**_](#_glossary-c-component) of the [_**GameObject**_](#_glossary-g-gameobject) can be viewed, to the ‘Controller’ field of the [_**Animator**_](#1b-animator) [_**Component**_](#_glossary-c-component). Now, when we select that [_**GameObject**_](#_glossary-g-gameobject) and navigate to the [_**Animator**_](#1b-animator) tab (located just to the right of the [_**Scene**_](#_glossary-s-scene) tab) we can view the [_**Animation(s)**_](#_glossary-a-animation) that are attached to that [_**GameObject**_](#_glossary-g-gameobject)/Animation Controller, and any Animation Parameters that the Animation Controller has as well.

//Add Fig here showing where to attach Animation Controller

### <a name="1b-adding-an-animation-layer"></a> Adding an Animation Layer
You may or may not notice that we don’t have any [_**Animation(s)**_](#_glossary-a-animation) attached to this new Animation Controller yet, but before we can add an [_**Animation(s)**_](#_glossary-a-animation), we will need to add an animation Layer. For our purposes, most things in the game will only have one animation Layer, which we will always title the ‘Base Layer‘. To add this ‘Base Layer’, in the [_**Animator**_](#1b-animator) tab select ‘Layers’ tab as shown in the figure below and click on the plus sign on the right hand side and name the layer ‘Base Layer‘. That’s all we have to do in this area, but we also have to add animation Parameters.

//Add a Fig showing 'Layers' tab within the 'Animator' tab...

### <a name="1b-adding-animation-parameters-to-an-animation-controller"></a> Adding Animation Parameters to an Animation Controller
Next we will add a Parameter to our Animation Controller which will serve as the ‘trigger’ to play our [_**Animation(s)**_](#_glossary-a-animation). While [_**Animation(s)**_](#_glossary-a-animation) and animation Parameters are different, we will basically use them in conjunctions. In other words, for every animation Parameter we have for an Animation Controller, we will also have a corresponding [_**Animations**_](#_glossary-a-animation) for that Parameter. That way we can change the state of a Parameter, (True/False, in our case) and turn [_**Animation(s)**_](#_glossary-a-animation) off and on accordingly. 

The code we have in the projects works by switching the [_**Animation(s)**_](#_glossary-a-animation) based on the current animation Parameter state. For example, if a character has a “WalkRight” Parameter, when the [_**Animation**_](#_glossary-a-animation) is triggered by pressing the button that makes the character move right, all other animation Parameters are set to “False” and the “WalkRight” parameter is set to “True”, which in turn changes the Animation state itself to “WalkRight“ and disables all other animation states.

To add a new Parameter, all you have to do is navigate to the [_**Animator**_](#1b-animator) tab, then below that you will see ‘Layer’ and ‘Parameter’. Select ‘Parameter’, and then click the + symbol to the lower right of the Parameter tab, and then select “Bool” (True/False) and name the Parameter. Keep in mind the Parameter itself should have the exact same name as whatever the name of the [_**Animation**_](#1b-animation) itself is or will be. So now that we have a ‘Base Layer‘ animation layer, and a Parameter for our animation, we can actually create an animation, and then attach some sprites to that animation. 

### <a name="1b-animation"></a> Animation
Now finally, let’s actually create an [_**Animation**_](#_glossary-a-animation). An [_**Animation**_](#_glossary-a-animation) is an asset that we create from Unity, meaning that there is an actual file that references that specific [_**Animation**_](#1b-animation). All of our animations should be created/placed in the ‘Assets/Resources/Art/Animations‘ folder. In this case, we are creating an [_**Animation**_](#_glossary-a-animation) for our 'NPC001' character so we should also navigate to the ‘Assets/Resources/Art/Animations/NPCs‘ subfolder. Once we have done so, right click in the right area of the [_**Project**_](#1a-project) tab and select ‘Create>Animation‘ and go ahead and name our [_**Animation**_](#_glossary-a-animation) ‘WalkRight’, as seen in [Fig 1.4a](#Fig1.4a) and [Fig 1.4b](#Fig1.4b) below.

<a name="Fig1.4a"></a>
![Image](https://www.dropbox.com/scl/fi/xgk86rfwalokm47okyhkz/ProjectReferenceGuide-v2-Fig1.4a-Screen-Shot-2022-12-31-at-1.39.23-PM.png?rlkey=zm9v2420rmq1ev83b3ctnfvjb&raw=1)
_<p align="center">Fig 1.4a - Creating Animations</p>_

<a name="Fig1.4b"></a>
![Image](https://www.dropbox.com/scl/fi/idnz7qdfjw45zshv1wlm4/ProjectReferenceGuide-v2-Fig1.4b-Screen-Shot-2022-12-31-at-1.39.57-PM.png?rlkey=fqt1b52ttayvtp81gsxdn54g6&raw=1)
_<p align="center">Fig 1.4b - Naming Animations</p>_

### <a name="1b-attaching-animations-to-gameobjects"></a> Attaching Animations to GameObject(s)
Now we have an [_**Animation**_](#_glossary-a-animation) that we can to add to our [_**Animator**_](#1b-animator) and start adding sprites to. To do this, navigate to the [_**Animator**_](#1b-animator) tab, and drag the ‘WalkRight‘ [_**Animation**_](#_glossary-a-animation) we just created into the right portion of the [_**Animator**_](#1b-animator) tab, where the ‘Entry’, ‘Any State‘ and ‘Exit’ states can be seen. It will automatically be attached to the ‘Entry’ state, so that the ‘WalkRight’ [_**Animation**_](#_glossary-a-animation) becomes the default [_**Animation**_](#_glossary-a-animation) applied to this [_**GameObject**_](#_glossary-g-gameobject) whenever it is first loaded into the game world. Now normally, we would probably want the ‘IdleRight‘ or ‘IdleLeft’ [_**Animation(s)**_](#_glossary-a-animation) to be the default [_**Animation(s)**_](#_glossary-a-animation) applied to a character but for example purposes, let’s continue using the ‘WalkRight’ [_**Animation**_](#_glossary-a-animation) and follow through with that just for illustrative purposes.

//Add Fig here show how to add animations to the Animator...

So, now that we have added this [_**Animation**_](#_glossary-a-animation) to this [_**GameObject**_](#_glossary-g-gameobject)’s [_**Animator**_](#1b-animator), we can now navigate to the [_**Animation**_](#1b-animation) tab to the right of the [_**Animator**_](#1b-animator) tab as seen below, and now we have the option to select the ‘WalkRight‘ [_**Animation**_](#_glossary-a-animation) we just added to the [_**Animator**_](#1b-animator) in a drop down menu. In order to actually add sprites to this ‘WalkRight‘ [_**Animation**_](#_glossary-a-animation) we must drag them from the [_**Project**_](#1a-project) tab into the right portion of the [_**Animation**_](#1b-animation) tab shown in the image below. Once moved, they are assigned to the ‘WalkRight‘ [_**Animation**_](#_glossary-a-animation), and can be reordered as needed to produce the correct appearance and can also be spread out to lengthen a particular frame of [_**Animation**_](#_glossary-a-animation).

<a name="Fig1.5"></a>
![Image](https://www.dropbox.com/scl/fi/qw5xzk1rys1yd0iyn7wma/ProjectReferenceGuide-v2-Fig1.5-Screen-Shot-2022-12-31-at-5.50.52-PM.png?rlkey=fv34wtnrjjttg71p3o45mr8ss&raw=1)
_<p align="center">Fig 1.5 - Animation Tab</p>_

We can also preview the [_**Animation**_](#_glossary-a-animation) here in the [_**Animation**_](#1b-animation) tab just by pressing the play button. But in order to make our ‘WalkRight’ [_**Animation**_](#_glossary-a-animation) loop so that it plays over and over as long as the ‘WalkRight’ parameter is true, we have to navigate to where we first created the ‘WalkRight’ [_**Animation**_](#_glossary-a-animation) in the ‘Resources/Art/Animations/NPC‘ folder in the [_**Project**_](#1a-project) tab and select it. Now view in the [_**Inspector**_](#1a-inspector) and check the ‘Loop Time’ option as seen in Fig below.

//Add Fig here showing the Loop Time option

Note that we can also alter the speed of the [_**Animation**_](#_glossary-a-animation) by changing the ‘Samples’ in the [_**Animation**_](#1b-animation) tab as well, which is essentially the FPS (frames per second) of the [_**Animation**_](#_glossary-a-animation). Typically we want a lower number for most [_**Animations**_](#_glossary-a-animation) such as walking, jumping, etc., typically around 8-12, but attack [_**Animations**_](#_glossary-a-animation) and some other [_**Animations**_](#_glossary-a-animation) might look better at a higher Sample rate.

### <a name="1b-creating-animation-transitions"></a> Creating Animation Transitions
To make transitions to new [_**Animations**_](#_glossary-a-animation), just right click on the initial state we want the transition to come from (typically ‘Any State’ for our purposes, though we may later require more complex animation transitions), click ‘Make Transition’ and just click on the [_**Animation**_](#_glossary-a-animation) you want to transition to.

For most of our [_**Animation(s)**_](#_glossary-a-animation), transitions will be pretty simple. Essentially what we want for most of our humanoid characters will look something like [Fig 1.6](#Fig1.6) below: 

<a name="Fig1.6"></a>
![Image](https://www.dropbox.com/scl/fi/dy6gvyb7v9ohby50cbnos/ProjectReferenceGuide-v2-Fig1.6-Screen-Shot-2022-12-31-at-7.55.35-PM.png?rlkey=fit2gvdwjfyhyhdu24nl9xozf&raw=1)
_<p align="center">Fig 1.6 - Animation Transitions</p>_

This is so every [_**Animation**_](#_glossary-a-animation) can be reached from any other state, or ‘Any State’, and we want the default [_**Animation**_](#_glossary-a-animation) to be the ‘IdleRight’ (or sometimes ‘IdleLeft’). Because this process is a bit tedious and complex, this is why we will use the Player character as a template for all other character [_**Animations**_](#_glossary-a-animation) once he is fully animated the way he should be in order to save time and work.

# <a name="2-creating+editing-maps"></a> Creating & Editing Maps
## <a name="2a-tiles"></a> Tiles

Before adding a [_**Tileset**_](#_glossary-t-tileset) to Tiled to build a map, it is best practice to add the [_**Tileset**_](#_glossary-t-tileset) into Unity first and then using that same art file, load the art [_**Tileset**_](#_glossary-t-tileset) into Tiled so that when the Map is saved from Tiled as a ‘.json’ file, the art references the file location and is read properly into Unity when the Map is loaded in-game.

In order for the art to refer to the file location of the [_**Tileset**_](#_glossary-t-tileset), it also has to be embedded into the map. What that essentially means is that when the ‘.json’ file created from Tiled is opened, the path where the art is located is embedded as text referring to the file location as seen in [Fig 1.7](#Fig1.7) below:

<a name="Fig1.7"></a>
![Image](https://www.dropbox.com/scl/fi/8ycakmuajkf4rcqkkmhjm/ProjectReferenceGuide-v2-Fig1.7-Screen-Shot-2022-07-26-at-11.21.28-PM.png?rlkey=v22nru95hkyjx7kbj2oxg2qm0&raw=1)
_<p align="center">Fig 1.7 - Tiled .json file with Embedded Tileset</p>_

In Fig 1.7 on line 696, a reference to the ‘adventuregame.png’ file can be seen, which is the value of the “image” attribute in the .json file. In a file where the [_**Tileset**_](#_glossary-t-tileset) is not embedded, there is no actual reference to the location of the file, but rather a reference to the file location of the ‘.tsx’ or the unembedded [_**Tileset**_](#_glossary-t-tileset) file, which makes it impractical for telling Unity where the actual art is since Unity doesn't know or care what a .tsx file is, and a .tsx file can contain references to multiple art assets. This is why it is best practice to first import the art into the appropriate folder in Unity before creating and loading the [_**Tileset**_](#_glossary-t-tileset) art into Tiled and creating your map, and to ensure all the tiles and objects are embedded into the Tiled map as well.

### <a name="2a-adding-a-new-tileset-in-unity"></a> Adding a New Tileset in Unity

To add a new [_**Tileset**_](#_glossary-t-tileset) in Unity, first locate the most appropriate folder in the project to place the artwork. As mentioned earlier in the section on Project Structure, for now, [_**Tilesets**_](#_glossary-t-tileset) are divided into three categories: Dungeons, Towns and Overworld, and we can create new categories later or change how they are divided if for some reason it becomes too complex to navigate or a better system of categorization is later developed. When adding new [_**Tilesets**_](#_glossary-t-tileset), before actually importing the art for the [_**Tileset**_](#_glossary-t-tileset) into the project, first create a folder for the [_**Tileset**_](#_glossary-t-tileset) and give the folder the same name as the filename of the [_**Tileset**_](#_glossary-t-tileset) art itself without the file extension. For example, if .png file for the [_**Tileset**_](#_glossary-t-tileset) is named “adventuregame.png“, name the folder which will contain the .png file, “adventuregame“, and place the .png file art for that [_**Tileset**_](#_glossary-t-tileset) in that folder. Best practice is to copy/paste the name from the file directly when creating the new folder in order to avoid any spelling differences/mistakes.

We will also need to split the art into sprites or cells in order to create the tiles in Unity. The easiest way to split a [_**Tileset**_](#_glossary-t-tileset) up is by navigating to and selecting the [_**Tileset**_](#_glossary-t-tileset) art file in the [_**Project**_](#1a-project) tab. Before we do that though, in the [_**Inspector**_](#1a-inspector) tab, let's set the 'Resize Algorithm' property to 'Bilinear', set the 'Format' property to 'RGBA 32 bit'. Now we can actually split the art into cells, first make sure the art is set to ‘Multiple‘ and open up [_**Tileset**_](#_glossary-t-tileset) art in the Sprite Editor. Then from the Sprite Editor, in the top left of the window select the ‘Slice’ option, then for Type, select ‘Grid by Cell Size’. In this case, our cell size will be 16x16, because that is the size of the tiles we are working with. So, then in the Pixel Size X and Y, enter 16. Also for [_**Tilesets**_](#_glossary-t-tileset), we always want to select ‘Keep Empty Rects’, we will also always set our Pivot Point to Center, and our method to Delete Existing. Then we just click ‘Slice’ and our art has been sliced!

//Add a Fig here showing the Sprite information in the Inspector and the Sprite Editor

We will also need to actually create Tiles in Unity, so that they can be read by Unity in its native tile system. In order to do this, we need to open the Tile Palette by navigating to the Application window menu and selecting 'Window/2D/Tile Palette', which will open up another window. From here, we will need to create a new palette by navigating to the dropdown menu and selecting 'Create new Palette' as seen in the Fig below. Name the Tile Palette the same as the name of the .png art file, set the cell size to 'Manual' and then set the X and Y to 16. After doing this, it will ask you to save the Tile Palette somewhere, which we will save into the same folder as the artwork for the Tiles.

//Add Fig here showing Creating New Tile Palette, dragging artwork to palette grid area 

Then we will need to drag the artwork for the Tiles into the grid area of the Tile Palette window for the palette we just created as seen in the Fig above. Once we do this, Unity will open a window prompting us where we would like to generate the Tiles. Create a new folder in the same folder we have our Tile art, and just name it 'Tiles'. This is where the actual Tiles themselves that Unity renders will reside. Lastly, we need to go back to the .png file itself in the [_**Project**_](#1a-project) tab, right click on it, and select 'Create>Sprite Atlas' and then check the checkbox for 'Read/Write' enabled, set the 'Filter Mode' to 'Point', set the 'Max Texture Size' to 512 (or 1024 if needed, though it's doubtful we will need [_**Tilesets**_](#_glossary-t-tileset) of this size), and set the 'Format' to 'RGBA 32 bit'. Then lastly, we need to add the .png file to the Sprite Atlas by clicking on the + symbol under the 'Objects for Packing' / 'List is Empty' area. Unity will open a new window asking for a reference to an art file, start typing the name of your .png file here and select it. Now our Tiles are ready for rendering in Unity and for loading into Tiled!

//Add Fig here showing the Sprite Atlas settings

### <a name="2a-adding-a-new-tileset-in-tiled"></a> Adding a New Tileset in Tiled
To add a new [_**Tileset**_](#_glossary-t-tileset) to Tiled, first find where the artwork is located in Unity that we want to make a [_**Tileset**_](#_glossary-t-tileset) from. In Tiled, we have several options for adding a new Tileset. We can navigate to the Application window, and select 'File/New/New Tileset...'. There is also a 'New' icon in the Toolbar at the top of the Tiled menu which you can click and create a 'New Tileset' (or a 'New Map'). There is also a 'New Tileset' icon in the Tilsets Toolbar. 

### <a name="2a-placing-tiles-in-tiled"></a> Placing Tiles in Tiled
Ensure the ‘Stamp Brush’ tool is the active selected tool, indicated by the stamp icon on the upper portion of the Tiled Toolbar as circled in the Fig below. Also make sure you have the correct Layer you wish to place the Tiles onto selected in the Layers Window, and that you have selected the correct Tile you wish to place in the Tilesets window.

//Add Fig here showing the Stamp Brush circled

### <a name="2a-flipping+rotating-tiles-in-tiled"></a> Flipping/Rotating Tiles in Tiled
Flip a Tile on the x-axis: press the ‘x’ key while using the Stamp Brush tool.

Flip a Tile on the y-axis: press the ‘y’ key while using the Stamp Brush tool.

Rotate a Tile clockwise: press the ‘z’ key while using the Stamp Brush tool.

Rotate a Tile counter-clockwise: press ‘z’ + Shift keys while using the Stamp Brush tool.

### <a name="2a-adding-tile-animations-in-tiled"></a> Adding Tile Animations in Tiled
Adding Tile Animations in Tiled is fairly easy. Select the [_**Tileset**_](#_glossary-t-tileset) in Tiled you want to create the Animation from in the Tilesets window, and at the bottom of the Tilesets window there is an 'Edit Tileset' icon which when clicked will open the [_**Tileset**_](#_glossary-t-tileset) in a new tab in Tiled. From that window, there is a 'Tile Animation Editor' icon which resembles a film camera. Click on that icon which will open up the Tiled Editor Animation window in which you can see the Tiles in the [_**Tileset**_](#_glossary-t-tileset) in the right side of the window and an empty box on the left wise of the window. When you double click on a Tile in the right side of the window, it will appear in the left side of the window and be added to the Tile Animation. You can also adjust the duration of the frame of animation by either clicking to the right of the tile animation frame where the number is and inputting a number, or by tweaking the number in the area above the box with the tile animation frames are. Then to place the tile animation on the map,

## <a name="2b-objects"></a> Objects
‘Objects’ in this sense are used to place things on the map that do not have the limitation of being bound to the map by tile size or even placement on the tile grid. This can range from things like simple art elements for example, perhaps an ‘object set’ of trees that vary in size and should not be bound to the map by placing them on specific tiles or tile coordinates. Also, anything which the Player interacts with that might require specific code in order to function as intended ([_**Prefab**_](#_glossary-p-prefab)) will likely also be considered an ‘Object’. For example, Items (both ‘Power Ups’ and ‘Inventory’ type items), or interactive elements in the environment such as doors, switches, etc.,. So, the 'Apple' example we looked at earlier is a good example of an Object in this sense.

### <a name="2b-adding-new-objects-in-unity"></a> Adding New Objects in Unity
Just like Tiles, we should first import the artwork into Unity before creating an Object set in Tiled and placing the Object into the map. However, unlike Tiles, we should save each Object individually rather than saving all of them together into one .png file, they should each have their own .png file essentially.

In order to create the Object in Unity, we essentially just need to create a [_**Prefab(s)**_](#_glossary-p-prefab) for the Object. So first need to import the art for the Object and place it in the appropriate folder, which will be one of the subfolders of the ‘...Assets/Resources/Art/...’ folder, then drag and drop it from the [_**Project**_](#1a-project) tab into the [_**Hierarchy**_](#1a-hierarchy) or [_**Scene**_](#_glossary-s-scene) tab, as described in the [Creating Prefabs](#1a-creating-prefabs) section. Once the [_**GameObject**_](#_glossary-g-gameobject) exists in the current [_**Scene**_](#_glossary-s-scene), we can then drag it back from the 
[_**Hierarchy**_](#1a-hierarchy) or [_**Scene**_](#_glossary-s-scene) tab back into the [_**Project**_](#1a-project) tab but instead of putting it into the ‘...Assets/Resources/Art/...’ subfolder where we placed the art, we are going to place it into the corresponding ‘...Assets/Resources/Prefabs/...’ subfolder. Eventually, we will likely add a Sprite Atlas for Items, a Sprite Atlas for aesthetic Objects (such as environmental objects that the Player cannot interact with, etc., but for now this is unnecessary. We can work on this after the project has come together more.

### <a name="2b-adding-an-object-set-in-tiled"></a> Adding an “Object” Set in Tiled
To create an Object set in Tiled, we need to create a new Tileset but in the 'Type' field instead of 'Based on Tileset Image' we need to select 'Collection of Images', and be sure to select 'Embed in Map' also. Object sets should be logically based on types of Objects to some extent where possible. For example, in our 'AdventureWaterfall1' map, we have an Object set for 'Items' which consists of any Items the Player can interact with. We also have another Object set for '#Tools' which consists of things which serve a purpose for development but shouldn't be apparent or visible to the player themselves, such as entry points, portals, etc.,. 

### <a name="2b-placing-objects-in-tiled"></a> Placing Objects in Tiled
In order to place an Object onto a map, first we need to create an Object Layer by going to the Layer window and selecting the 'New Layer' icon towards the bottom of that area. After we create the Object Layer that we want to place our Objects on, make sure it is selected and then make sure the Object Tileset is selected in the Tilesets window. However, instead of using the 'Stamp Brush' tool, we want to make sure we have the 'Place Tile' tool selected in the Toolbar at the top which is indicated in Fig below. We also want to ensure that we have 'View/Snapping/Snap to Pixels' checked in the Application menu at the Top as indicated in Fig below. Even though we have 'Snap to Pixels' selected, it will base that off fof the center point of the object so if our height or width of the object is an odd number, the snapping will be off by a half pixel, which we can compensate for by padding the art a bit on the sides if desired to have placement exact but doesn't really matter all that much in the big picture.

//Add Fig here showing the 'Place Tile' tool
//Add Fig showing Snap to pixels

### <a name="2b-flipping+rotating-objects-in-tiled"></a> Flipping/Rotating Objects in Tiled
Flip an Object on the x-axis: press the ‘x’ key while using the Insert Tile tool.

Flip an Object on the y-axis: press the ‘y’ key while using the Insert Tile tool.

Rotate an Object clockwise: press the ‘z’ key while using the Insert Tile tool.

Rotate an Object counter-clockwise: press ‘z’ + Shift keys while using the Insert Tile tool.

## <a name="2c-layer-properties"></a> Layer Properties

### <a name="2c-layer-opacity-and-color-tint-in-tiled"></a> Layer Opacity and Color Tint in Tiled
In addition to all of the ways we can edit tiles and objects individually, we can also apply certain properties to Layers as well, including Layer Opacity and Color Tint, which is fairly easy to do. Just select the layer in the Layer window, and in the Properties window, we can see several attributes such as 'Name', 'Class' 'Visible', etc.,. If a layer has an 'Opacity' of 1.0, that is full opacity. To adjust it, simply click in the field where the '1.0' is and set it to whatever you like. You can also adjust the Color Tint of the layer similarly, except there it will say 'Not Set' (unless it has been already set to a certain tint, in which case an array of RGBA values will appear here, such as (255, 0, 0) [255] which is a full red tint). To the left of the Tint Color field is a small arrow which when clicked will open the 'Red', 'Green' and 'Blue' fields which can be adjusted as desired. At some point in the future, we are going to also add a method for changing the overlay layer that creates the "dark" effect which can be illuminated by equipping a lantern, though at this point is not yet functional. 

### <a name="2c-parallax-scrolling-in-tiled"></a> Parallax Scrolling in Tiled
Just like we can adjust the Layer Opacity and Color Tint in the Layer Properties, we can also set the Parallax X and Parallax Y variables to add a parallax effect to the layer. A higher value than 1.0 will move faster than the camera moves (use this for setting the layer in the foreground) and a lower value than 1.0 will move slower than the camera (use this for setting the layer in the background). At some point, we will also create a standardized method of creating a repeating layer effect for weather effects such as fog, rain, etc., which will repeat over and over from left to right or top to bottom or whatever needed, though at this point is not yet functional. 

### <a name="2c-other-layer-properties-in-tiled"></a> Other Layer Properties in Tiled
We can also set other various properties in the Layer Properties such as 'Name', 'Class', 'Visibility', 'Locked' or 'Horizontal Offset' or 'Vertical Offset', all of which are fairly straight forward and self explanatory. We may devise a way to utilize the 'Class' property to apply certain effects later, though at this point the 'Class' property is essentially pointless. 

## <a name="2d-map-properties"></a> Map Properties
### <a name="2d1-map-properties"></a>Map Properties
In addition to Tile Properties and Layer Properties, we can also set certain properties to the Map itself, though we don't really have a need to do so in most cases. You might find some use of altering the 'Parallax Origin' at some point. We also want to make sure that our 'Tile Layer Format' property is set to 'CSV', our 'Tile Render Order' is set to 'Right Down' and our 'Compression Level' is set to -1. You shouldn't use the 'Background Color' property to actually set the background color though because the code that renders the map into Unity doesn't read this value in at this point. Rather you should use the 'SKY' layer and paint the entire layer with the blank white tile from the Blank tileset and alter the 'Color Tint' of the Layer accordingly. 

## Creating A Game Build
If we want to create an actual build of the game that runs as an app built for various platforms (Windows, Mac, Linux, etc.,), all we have to do is select the 'File/Build Settings...' option in the Application window of Unity, ensure that we have added the Scenes we want to include in the build by checking them in the 'Scenes in Build' section, and ensure the correct platform is selected in the 'Target Platform' field. Then we can select 'Build and Run' at the bottom of the 'Build Settings' window, and then choose where we'd like the exported build to be saved and voila, build created!

# <a name="_glossary"></a> Glossary
[//]: # (## <a name="_glossary-numerical"></a> 0#)
## <a name="_glossary-a"></a> A
### <a name="_glossary-a-animation"></a> **Animation**
An animation in this sense does not refer to just the sprites themselves which compose the animation, but rather a Unity construct to which sprites can be attached. An animation can be created by right-clicking in the empty space of the right area in the [_**Project**_](#1a-project) tab and selecting ‘Create>Animation’ (towards the bottom of that menu). Essentially an animation represents a collection of sprites, along with some other metadata which determines the 'Samples' (frames per second/speed) of the animation and other various information relevant to rendering or processing the animation.

[//]: # (## <a name="_glossary-b"></a> B)
## <a name="_glossary-c"></a> C
### <a name="_glossary-c-component"></a> **Component**
A Component is a script which gives functionality to a GameObject. Unity comes installed with many standard Components. The most basic of which is the ‘Transform’ component. Every [_**GameObject**_](#_glossary-g-gameobject) automatically has a Transform component when they are created, which indicates its physical location in the game world (an X/Y/Z coordinate used to position the [_**GameObject**_](#_glossary-g-gameobject) in the game world). There are many other standard Components such as the SpriteRenderer, which renders a 2D image which most of our art assets will probably have. Any custom written scripts are also considered Components. You can learn more about individual Components and what they do in the Unity 2019.4 LTS Manual here [https://docs.unity3d.com/2019.4/Documentation/Manual/](https://docs.unity3d.com/2019.4/Documentation/Manual/)

[//]: # (## <a name="_glossary-d"></a> D)
[//]: # (## <a name="_glossary-e"></a> E)
[//]: # (## <a name="_glossary-f"></a> F)
## <a name="_glossary-g"></a> G
### <a name="_glossary-g-gameobject"></a> **GameObject**
Unity defines a GameObject as a “Base class for all entities in Unity Scenes.” Essentially, everything that can be placed into the Game World is a GameObject. Including sprites, tile maps, the camera, and UI elements.

[//]: # (## <a name="_glossary-h"></a> H)
[//]: # (## <a name="_glossary-i"></a> I)
[//]: # (## <a name="_glossary-j"></a> J)
[//]: # (## <a name="_glossary-k"></a> K)
[//]: # (## <a name="_glossary-l"></a> L)
[//]: # (## <a name="_glossary-m"></a> M)
[//]: # (## <a name="_glossary-n"></a> N)
[//]: # (## <a name="_glossary-o"></a> O)
## <a name="_glossary-p"></a> P
### <a name="_glossary-p-prefab"></a> **Prefab**
A Prefab is an extension of a [_**GameObject**_](#_glossary-g-gameobject) that has been saved as a predefined, specific instance of that GameObject. In our project, almost everything will have a Prefab, besides tiles. Essentially anything that interacts with the player or the world. The Player, NPCs, Enemies, Items, etc., will all have a corresponding Prefab that has all the of the appropriate functionality for the [_**GameObject**_](#_glossary-g-gameobject) saved so that it can be loaded into the world in a specific way.

[//]: # (## <a name="_glossary-q"></a> Q)
[//]: # (## <a name="_glossary-r"></a> R)
## <a name="_glossary-s"></a> S
### <a name="_glossary-s-scene"></a> **Scene**
A Scene is essentially the equivalent of a level. Each Scene is loaded from the project separately. Scenes should be named the same name as the Tiled map upon which they are based. For example if the name of the Tiled map is “Dungeon1.json“, the Scene should be named “Dungeon1“. The reason being that the MapManager script uses the Scene name to load the appropriate map from the ‘...Assets/Resources/Maps’ folder.
## <a name="_glossary-t"></a> T
### <a name="_glossary-t-tileset"></a> **Tileset**
A collection of tiles contained in a single ‘.png’ file. Tilesets are split when importing into Tiled / Unity respectively. Standard tile size for our project is 16 x 16 pixels. No spacing between tiles in the art file. “Blank” or “empty” tiles (a completely transparent area devoid of any pixels in a single tile area) in the Tileset are also considered tiles and will be assigned a number ID/index of their own upon splitting the Tileset.

[//]: # (## <a name="_glossary-u"></a> U)
[//]: # (## <a name="_glossary-v"></a> V)
[//]: # (## <a name="_glossary-w"></a> W)
[//]: # (## <a name="_glossary-x"></a> X)
[//]: # (## <a name="_glossary-y"></a> Y)
[//]: # (## <a name="_glossary-z"></a> Z)
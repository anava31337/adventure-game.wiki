![Project Reference Guide](https://www.dropbox.com/s/8gaqs5lsl30318s/Screen%20Shot%202023-05-22%20at%209.11.10%20PM%20%40%20300ppi.png?raw=1)

 _Note: The project now runs on **Unity 2022.3.52f1** (up from 2019.4.28f1); the interface is nearly identical, so all the original instructions still apply._

> **What's new in version 3.0:** A lot of what we used to do by hand in Unity now happens automatically when a map is saved in Tiled, so several of the older sections have been simplified. There are also new sections for [NPCs](#7-npcs), [Items & Drops](#8-items), [Time, Light & Saving](#9-time), [Menus](#10-menus) and [Testing](#11-testing), and quite a bit more in [Creating & Editing Maps](#2-creating+editing-maps). If you're looking for a particular tool, there is a [list of all of them](#11d-tools), and if something isn't working, start with [this list](#11c-troubleshooting).


<!---
# Contents

## [Getting Started](#1-getting-started)
### [Useful Links](#1a-useful-links)
### [Working in Unity](#1a-working-in-unity)
- [Navigating the Interface](#1a-navigating-the-interface)
- [Scene](#1a-scene)
- [Hierarchy](#1a-hierarchy)
- [Project](#1a-project)
- [Game](#1a-game)
- [Inspector](#1a-inspector)
- [Components](#1a-components)
- [Status Bar](#1a-status-bar)
- [Project Structure](#1a-project-structure)
- [Adding Assets](#1a-adding-assets)
- [Adding New GameObject(s)](#1a-adding-new-gameobjects)
- [Sprite Editor](#1a-sprite-editor)
- [Creating Prefabs](#1a-creating-prefabs)
### [Working with Animations in Unity](#1b-working-with-animations)
- [Animator](#1b-animator)
- [Adding an Animation Controller to a GameObject](#1b-adding-an-animation-controller-to-a-gameobject)
- [Adding an Animation Layer](#1b-adding-an-animation-layer)
- [Adding Animation Parameters to an Animation Controller](#1b-adding-animation-parameters-to-an-animation-controller)
- [Animation](#1b-animation)
- [Attaching Animations to GameObject(s)](#1b-attaching-animations-to-gameobjects)
- [Creating Animation Transitions](#1b-creating-animation-transitions)

## [Creating & Editing Maps](#2-creating+editing-maps)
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
### [Layer Names That Do Something](#2e-layer-names)
### [Saving a Map](#2f-saving-maps)
### [Making a New Level](#2g-new-level)
### [Day & Night Versions of a Level](#2h-day-night)
### [Start Points & Portals](#2i-portals)
### [Changing Colors (Color Groups)](#2j-colors)
### [Map Light](#2k-light)
### [Treasure Chests](#2l-chests)
### [Destruct Blocks](#2m-blocks)
### [Worlds (Really Big Maps)](#2n-worlds)

## [NPCs](#7-npcs)
### [Placing an NPC in Tiled](#7a-placing)
### [Walking Around](#7b-walking)
### [Adding New NPC Art](#7c-art)
### [NPC Attributes](#7d-hostile)
### [Innkeepers & Campsites](#7e-inns)

## [Dialogue Tree Editor](#3-dialogue-tree-editor)
### [Opening the Editor](#3a-opening)
### [Anatomy of the Editor Window](#3b-anatomy)
### [Building a Conversation](#3c-building)
### [Connecting Nodes & Options](#3d-connecting)
### [Character Names & Portraits](#3e-character)
### [Quest Events on Nodes](#3f-quest-events)
### [Creating a Quest](#3i-quests)
### [Saving & Loading Dialogue Trees](#3g-saving)
### [Putting a Conversation on an NPC](#3h-npc)

## [Items & Drops](#8-items)
### [Creating a New Item](#8a-new-item)
### [What Enemies Drop](#8b-drops)

## [Terrain Effects](#4-terrain)
### [Surface Terrain vs. Volume Terrain](#4a-surface-vs-volume)
### [Creating a Terrain Modifier](#4b-creating-modifier)
### [Applying Surface Terrain](#4c-surface)
### [Applying Volume Terrain (Water, Quicksand)](#4d-volume)
### [Swimming](#4e-swimming)

## [The Player](#5-player-abilities)
### [Controls](#5-controls)
### [How Abilities Work](#5a-how)
### [Gear & Powers](#5e-gear)
### [The Shield](#5f-shield)
### [Stamina & Endurance](#5g-stamina)
### [Leveling Up](#5h-leveling)
### [The Whip / Hookshot](#5b-whip)
### [The Bow & Arrow](#5c-bow)
### [Hook Points](#5d-hookpoints)

## [Enemy Behaviors](#6-enemy-behaviors)
### [Placing Enemies & Bosses in Tiled](#6g-placing)
### [Adding a New Enemy](#6h-new-enemy)
### [Enemy Attributes](#6i-attributes)
### [Mixing & Matching Behaviors](#6a-mixing)
### [Movement: Patrol, Jump, LedgeStop](#6b-movement)
### [Awareness: Sight, Chase, Flee](#6c-awareness)
### [Combat: Projectile, Swing, ContactDamage](#6d-combat)
### [Special Behaviors: WallCrawler, BouncyBody, EnemyLobber & Eggs](#6j-special)
### [Reactions: HealthState, SpawnEnemy](#6e-reactions)
### [Wiring Behaviors Together with Events](#6f-events)

## [Time, Light & Saving](#9-time)
### [How Time Passes](#9a-time)
### [Light Settings](#9b-light-settings)
### [Saving the Game](#9c-saving)

## [Menus](#10-menus)
### [Options & Colors](#10a-options)
### [Inventory Layout](#10b-inventory)

## [Testing](#11-testing)
### [The Debug Menu](#11a-debug-menu)
### [Starting Items for Testing](#11b-test-items)
### [When Something Isn't Working](#11c-troubleshooting)
### [Everything in the 'Window/Tools' Menu](#11d-tools)

## [Creating A Game Build](#7-game-build)

## [Glossary](#_glossary)
-->

# <a name="1-getting-started"></a> Getting Started

## <a name="1a-useful-links"></a> Useful Links
- [Tiled Map Editor Documentation](https://doc.mapeditor.org/en/stable/)
- [Unity 2022.3 User Manual](https://docs.unity3d.com/2022.3/Documentation/Manual/index.html)
- [Unity 2022.3 Scripting API](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/index.html)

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
[_**Scene**_](#1a-scene) view is where we can move and manipulate [_**GameObject(s)**_](#_glossary-g-gameobject) in the physical space of the ‘game world’. Almost everything in Unity is considered a [_**GameObject**_](#_glossary-g-gameobject). If it’s in the game, chances are it is derived from a [_**GameObject**_](#_glossary-g-gameobject). They are essentially the building blocks of making games in Unity. A [_**Prefab(s)**_](#_glossary-p-prefab) is very similar to a [_**GameObject**_](#_glossary-g-gameobject), except that it has been predefined by the user to always behave in a specific way or perform a specific function. [_**GameObject(s)**_](#_glossary-g-gameobject)(though usually [_**Prefab(s)**_](#_glossary-p-prefab)) can be dragged and dropped from the [_**Project**_](#1a-project) tab directly into the [_**Scene**_](#1a-scene) view/game world.

### <a name="1a-hierarchy"></a> Hierarchy
A list of all the [_**GameObject(s)**_](#_glossary-g-gameobject) in the current [_**Scene**_](#_glossary-s-scene) is displayed here in a list format. This is almost the same as the [_**Scene**_](#1a-scene) view in the sense that [_**GameObject(s)**_](#_glossary-g-gameobject) can be placed here directly from the [_**Project**_](#1a-project) tab, yet it can be easier to find and select specific [_**GameObject(s)**_](#_glossary-g-gameobject) here due to the list format, particularly if you know the name of the [_**GameObject**_](#_glossary-g-gameobject) in a [_**Scene**_](#_glossary-s-scene) where there may be hundreds or even thousands of [_**GameObject(s)**_](#_glossary-g-gameobject).

### <a name="1a-project"></a> Project
This is where we navigate to the location of the files used in the project and add new art and other assets to the project. Notice that this is displayed in both in List format, on the left portion of the tab (for folder navigation only, not for selecting or adding new files), and Icon format in the right portion of the tab (for dragging and dropping assets, examining details of selected assets, etc.,). 

Assets such as art and music or sound effect files can be added to the project by dragging/dropping from a file navigation application such as Windows Explorer or Finder (if using Mac OS) into the [_**Project**_](#1a-project) tab. Add new assets ([_**GameObject(s)**_](#_glossary-g-gameobject), [_**Prefab(s)**_](#_glossary-p-prefab), etc.,) to the current [_**Scene**_](#_glossary-s-scene) by dragging from this right area and moving them to either the [_**Hierarchy**_](#1a-hierarchy) tab, or to the [_**Scene**_](#1a-scene) view tab directly. _Note that Music/Sound Effect assets can NOT be dragged/dropped into the [_**Scene**_](#1a-scene) directly like this, and we won't usually drag sprites in their raw form into the [_**Scene**_](#1a-scene) directly either unless we are working on creating a new [_**Prefab**_](#_glossary-p-prefab). See more on this in the [Adding New GameObject(s)](#1a-adding-new-gameobjects) section._

### <a name="1a-game"></a> Game
This is where we can see a preview of the game, approximately as the player should see it. Some things (such as UI elements, because they are based on screen position and may be too large to fit within this window) may look strange here, and resolution can be a bit distorted based on how big the window and the application itself are scaled in your OS. In other words, this view likely won’t be pixel perfect, and may even play worse in terms of performance and quality than if you were to create an actual build, (which we will go over later) but it is sufficient for most general testing purposes. Game view can also be set to ‘Maximize on Play‘ with the click of a button just under the Game tab to the right indicated in [Fig 1.2](#Fig1.2) below, though even when maximized resolution will still be distorted based on window size. 

<a name="Fig1.2"></a>
![Image](https://www.dropbox.com/scl/fi/bvth3imounvybya1oxrvu/ProjectReferenceGuide-v2-Fig1.2-Screen-Shot-2022-08-06-at-12.56.05-PM.png?rlkey=0l60ph6lq9r0ow7mfmcrfmxhg&raw=1)
_<p align="center">Fig 1.2 - Maximize on Play</p>_

### <a name="1a-inspector"></a> Inspector
Here we can inspect information of specific [_**GameObject(s)**_](#_glossary-g-gameobject) and other assets by selecting them in the current [_**Scene**_](#1a-scene) or [_**Hierarchy**_](#1a-hierarchy) tab, or also by selecting them within the [_**Project**_](#1a-project) tab. This is also where we attach new [_**Component(s)**_](#_glossary-c-component) to [_**GameObject(s)**_](#_glossary-g-gameobject), and by doing so, add new functionality to them. All of the [_**Component(s)**_](#_glossary-c-component) (and by extension, any public or ‘serialized’ variables) attached to a given [_**GameObject**_](#_glossary-g-gameobject) can be viewed and altered here.

### <a name="1a-components"></a> Components
Looking back at [Fig 1.1](#Fig1.1), we can see the ‘Player’ [_**Prefab(s)**_](#_glossary-p-prefab) is selected in the [_**Hierarchy**_](#1a-hierarchy) tab, and in the [_**Inspector**_](#1a-inspector), we can see the Transform, SpriteRenderer, Animator and RigidBody [_**Components**_](#_glossary-c-component) that are attached to the ‘Player’. Each of these [_**Components**_](#_glossary-c-component) has different variables, which can be altered to change the behavior of the [_**GameObject**_](#_glossary-g-gameobject) they are attached to in some way. 

For example, the Transform [_**Component**_](#_glossary-c-component) has X/Y/Z variables for each Position, Rotation and Scale, which as you may already be aware or have guessed, are used to define the position, rotation and scale of the selected [_**GameObject**_](#_glossary-g-gameobject) in the game world. The Transform [_**Component**_](#_glossary-c-component) is automatically attached to all [_**GameObjects**_](#_glossary-g-gameobject) by default and cannot be deleted or removed, but other [_**Components**_](#_glossary-c-component) can be added or removed as needed for functionality. Any scripts that are custom written for the project are also attached just like [_**Components**_](#_glossary-c-component).

### <a name="1a-status-bar"></a> Status Bar
The thin bar along the very bottom of the Unity window. It shows the most recent message from the [_**Console**_](#_glossary3-console), and clicking on it opens the Console itself so that we can read the rest.

### <a name="1a-project-structure"></a> Project Structure
Not a Unity specific term, but one we will use to describe the structure of folder/file organization for the project. Project file structure may evolve over time and if it can be improved upon for the sake of organization, ease of use or practicality, should be, but for now the overall structure should be fairly adequate for keeping track of where things should go. It may be a good idea to familiarize yourself with where particular assets (art, music, sounds, [_**Prefab(s)**_](#_glossary-p-prefab), etc.,) are kept, as well as the overall file structure in general.

Everything we work with on a regular basis is in the ‘Assets/Resources’ folder:

| Folder | What's in it |
|---|---|
| ‘Art’ | All of the artwork |
| ‘Data’ | The numbers behind things: characters, quests, status effects, etc., (see [_**Data Asset**_](#_glossary3-dataasset)) |
| ‘Dialogue Trees’ | Conversations |
| ‘Items’ | What each item is and what it does |
| ‘Maps’ | Tiled maps. The tilesets are in the ‘Tilesets’ subfolder |
| ‘Prefabs’ | [_**Prefabs**_](#_glossary-p-prefab), organized almost the same way as the ‘Art’ folder |
| ‘Sounds’ | Music and sound effects |
| ‘MapData’ | Created by Unity from our maps. Never edit anything in here, it gets replaced automatically |

### <a name="1a-adding-assets"></a> Adding Assets
Adding and keeping art, music, sound effects, map files, etc., organized should be fairly straightforward. As stated previously, Assets can be added directly to the project by dragging/dropping from a file navigation application such as Windows Explorer or Finder (if using Mac OS) into the [_**Project**_](#1a-project) tab. Each type of Asset has a specific folder that it should be kept in. All of the Art assets, such as character sprite sheets or [_**Tilesets**_](#_glossary-t-tileset) are stored under the 
‘...Assets/Resources/Art’ folder, as highlighted in the [Fig 1.3](#Fig1.3) below, each with their own appropriate folders.

<a name="Fig1.3"></a>
![Image](https://www.dropbox.com/scl/fi/mit9srdbbrvme7hue2moc/ProjectReferenceGuide-v2-Fig1.3-Screen-Shot-2022-08-06-at-2.37.26-PM.png?rlkey=yol2hrodrm1gnhscci9aelcxe&raw=1)
_<p align="center">Fig 1.3 - Adding Art Assets to Project</p>_

The arrow to the left of the folder icon can be used to expand or collapse each set of folders/subfolder(s). You will notice there are many subfolders in the Art resources folder such as Animations, Animation Controllers, Debug, Effects, Items, NPCs, etc.,. Each of these folders are pretty self-explanatory except for a few. You would put art for the Player character in the ‘Assets/Resources/Art/Player’ folder, art for the NPCs and enemies in their respective ‘Enemies’, and ‘NPCs’ folders, etc., It is also important to note that the ‘Assets/Resources/Art‘ folder structure and the ‘Assets/Resources/Prefabs‘ folder structure are very similar, though serve different purposes. It is important to make sure we are placing art into the ‘Resources/Art‘ folder, and not the ‘Resources/Prefabs’ folder.

[_**Tilesets**_](#_glossary-t-tileset) as of right now have three subfolders into which they are divided, ‘Overworld‘, ‘Dungeons’ and ‘Towns’, but we could further subdivide those into different categories later if desired, this just seemed like a basic way to organize different types of locations the player may encounter.

### <a name="1a-adding-new-gameobjects"></a> Adding New GameObject(s)
Most of the time, when we are creating new [_**GameObject(s)**_](#_glossary-g-gameobject) (or [_**Prefab(s)**_](#_glossary-p-prefab)) it is generally because we are adding a sprite into the game to create some sort of visual element that may or may not interact with the game world in some way. This process is pretty simple, as we can directly drag and drop any given sprite directly from the Art folder it is contained in, into the [_**Hierarchy**_](#1a-hierarchy) or [_**Scene**_](#1a-scene) view, which will automatically attach that sprite to a new [_**GameObject**_](#_glossary-g-gameobject) with a Sprite Renderer (and Transform) [_**Component**_](#_glossary-c-component) and place in it the game world via the [_**Scene**_](#1a-scene) view or [_**Hierarchy**_](#1a-hierarchy) tab. If we are using art which contains multiple sprites in a single file, such as sprite sheets for characters, or [_**Tilesets**_](#_glossary-t-tileset) for tiles, we must first let Unity know that the artwork contains multiple sprites and we must then slice the art into different ‘cells’ using the Sprite Editor. 

To do this we must access the Sprite Editor window, and first select the art file (the actual .png file, not the GameObject/Prefab) in the [_**Project**_](#1a-project) tab, and then view the Import Settings of the art asset in the [_**Inspector**_](#1a-inspector) tab. Within the [_**Inspector**_](#1a-inspector) tab will be a ‘Sprite Editor‘ button which will open the Sprite Editor.
Alternatively, you can use the Unity toolbar at the top of the Unity application and navigate to Window/2D/Sprite Editor, though you must still first select the artwork you want to edit via the [_**Project**_](#1a-project) tab in order to open that art in the Sprite Editor.

### <a name="1a-sprite-editor"></a> Sprite Editor
Using the Sprite Editor, we can split a single .png sprite sheet file into a multi-cell or multi-framed art asset, allowing us to then make tiles or animations from that art. There are different ways in which we can split or slice artwork, which way we do so depends on what kind of art we are working with and what we intend to do with it. We will go over this process in further detail later on.

### <a name="1a-creating-prefabs"></a> Creating Prefabs
We have learned how we can create [_**GameObject(s)**_](#_glossary-g-gameobject) from art files and how to work with them a bit, and we have talked about [_**Prefab(s)**_](#_glossary-p-prefab) but what exactly is a [_**Prefab**_](#_glossary-p-prefab)? Simply stated it is a predefined [_**GameObject**_](#_glossary-g-gameobject). We will mostly use them for things that the player interacts with, including doors, Items, NPCs, Enemies, etc.,. but we will also create [_**Prefab(s)**_](#_glossary-p-prefab) for Objects, which in this sense means any non-tile artwork that is used for making Tiled maps but isn't strictly limited to being placed on specific tile nodes.

For example, if we were to create an Item such as an Apple and we want to add some code to heal the player whenever they pick one up in the world, it is useful to make a [_**Prefab(s)**_](#_glossary-p-prefab) which always has the predefined behavior of an Apple. Basically it serves as the template or blueprint from which we will use to generate all Apples into the game world.

To make that example a bit more concrete, let’s imagine how we would create that Apple “template” or [_**Prefab**_](#_glossary-p-prefab). First, we would need the art for the Apple obviously. Then, we would add that art into the project via the appropriate Art folder. In this case, perhaps the ‘...Assets/Resources/Art/Items/Power Ups’ folder would be a good location to place to drop this type of art. After that, we can grab it from the folder we just placed in, drag and drop it into the [_**Hierarchy**_](#1a-hierarchy) tab, and we can see that we now have a visual representation of our Apple in the game world, and have created a [_**GameObject**_](#_glossary-g-gameobject) of an Apple by doing this. Which is great, but what about the behavior of an Apple? Well, if we want our character or other objects in the world to “collide“ with the Apple, then we will also want to add a [_**Component**_](#_glossary-c-component) called a BoxCollider2D. 

We can add this [_**Component**_](#_glossary-c-component) by selecting the Apple in the [_**Hierarchy**_](#1a-hierarchy) tab, viewing the [_**Components**_](#_glossary-c-component) attached to the Apple in the [_**Inspector**_](#1a-inspector) tab, and then at the bottom of the [_**Inspector**_](#1a-inspector) tab, there is a button labeled ‘Add Component’ which we can click to bring up a pop up menu. In this pop up menu, we can actually do a search for the component we are looking for if we know the name of the [_**Component**_](#_glossary-c-component) (BoxCollider2D, in this case) or we can browse through different categories of [_**Components**_](#_glossary-c-component), most of which come with Unity. This is also where any Scripts or code that are custom written for our game can be attached to different [_**GameObject(s)**_](#_glossary-g-gameobject) as well.

_Note: The Apple is still a good example of how a [_**Prefab**_](#_glossary-p-prefab) works, but items specifically no longer need a script of their own. See [Creating a New Item](#8a-new-item) for how we do it now._

Speaking of code that is written specifically for the project, there would also likely be another script called ‘Apple’ that would be attached to this ‘Apple’ [_**GameObject**_](#_glossary-g-gameobject) in order to make it behave like we want the apple to behave for our purposes. For example, if we want it to heal the hero’s HP or perhaps we want the apple to be able to fall from a tree and disappear if the player doesn’t grab the apple within 30 seconds, or something to that effect. We would first have to write the code in order to actually make the apple disappear or to heal the player or whatever we want the apple to do, and then add or attach that code to the ‘Apple’ [_**GameObject**_](#_glossary-g-gameobject) the same way we would add a [_**Component**_](#_glossary-c-component).

So, now we have our 'Apple' set exactly the way that we want all the apples in the game to behave. We can now make a [_**Prefab(s)**_](#_glossary-p-prefab) from it, so that when we generate our apples from the code that loads the game maps, and by extension the items and characters that inhabit the world, all the apples generated from that code will load an exact copy of this apple template or [_**Prefab**_](#_glossary-p-prefab). All we have to do to create a [_**Prefab**_](#_glossary-p-prefab), is to drag this ‘Apple’ [_**GameObject**_](#_glossary-g-gameobject) we have edited over from the [_**Hierarchy**_](#1a-hierarchy) tab into the [_**Project**_](#1a-project) tab in the appropriate ‘...Assets/Resources/Prefabs’ folder. This is why the ‘...Assets/Resources/Art’ folder and the ‘...Assets/Resources/Prefabs’ folder are structured almost identically, because in Tiled we refer to the location of the actual art file to generate the Tiled map, but in Unity we load any ‘Objects’ as [_**Prefab(s)**_](#_glossary-p-prefab), so it is fairly simple to tell Unity where the [_**Prefab(s)**_](#_glossary-p-prefab) is located based on Tiled map data and the location of the art that Tiled is referring to.

## <a name="1b-working-with-animations"></a> Working with Animations in Unity
> **Good news:** NPCs and enemies placed in Tiled now have their walking and standing animations created automatically from their sprite sheets (see [Adding New NPC Art](#7c-art) and [Adding a New Enemy](#6h-new-enemy)), so most of the time you can skip this section entirely. It is still worth knowing for the hero, attack animations, bosses, or anything else out of the ordinary.

Creating [_**Animations**_](#_glossary-a-animation) that can be used in-game is a bit of a tedious process but it is important to understand, though we will rarely ever actually animate a [_**GameObject**_](#_glossary-g-gameobject) from scratch. Most of the elements in the game that require [_**Animation**_](#_glossary-a-animation) are characters; NPCs, Enemies, etc.,. As such, once we have our Player character fully animated, we will use them as the base template for all other humanoid character too, though some might require additional animation work on a case by case basis as well.

### <a name="1b-animator"></a> Animator
Before we can begin to actually animate anything though, first the [_**GameObject**_](#_glossary-g-gameobject) we want to animate must have an an ‘[_**Animator**_](#1b-animator)' [_**Component**_](#_glossary-c-component) attached to that [_**GameObject**_](#_glossary-g-gameobject). To do this, ensure the [_**GameObject**_](#_glossary-g-gameobject) we want to animate is selected, then in the [_**Inspector**_](#1a-inspector) tab, click on the 'Add Component' button and start typing 'Animator' into the search bar and then select it by clicking on it.

### <a name="1b-adding-an-animation-controller-to-a-gameobject"></a> Adding an Animation Controller to a GameObject
The ‘[_**Animator**_](#1b-animator)’ [_**Component**_](#_glossary-c-component) must also have a corresponding ‘Animation Controller’ to reference. In order to do this, we must first create an Animation Controller for the [_**GameObject**_](#_glossary-g-gameobject). Navigate to the ‘Assets/Resources/Art/Animation Controllers’ folder in the [_**Project**_](#1a-project) tab. To create an Animation Controller for an NPC character, let's navigate to the ‘Assets/Resources/Art/Animation Controllers/NPC’ subfolder as well. We can go ahead and right click anywhere in the empty space of the right area of the [_**Project**_](#1a-project) tab and select ‘Create>Animation Controller’ as seen in Fig below, and go ahead and name the Animation Controller we just created ‘NPC001’. Note that each character or thing we wish to animate will require its own Animation Controller in order to have unique animations.

//Add Fig here showing Creation of Animation Controller

Now that we have an Animation Controller created for our NPC character, we can go ahead and attach it to a [_**GameObject**_](#_glossary-g-gameobject) by selecting the [_**GameObject**_](#_glossary-g-gameobject) in the [_**Hierarchy**_](#1a-hierarchy) tab or [_**Scene**_](#1a-scene) view, then dragging the ‘NPC001’ Animation Controller we just created into the [_**Inspector**_](#1a-inspector) tab where the [_**Components**_](#_glossary-c-component) of the [_**GameObject**_](#_glossary-g-gameobject) can be viewed, to the ‘Controller’ field of the [_**Animator**_](#1b-animator) [_**Component**_](#_glossary-c-component). Now, when we select that [_**GameObject**_](#_glossary-g-gameobject) and navigate to the [_**Animator**_](#1b-animator) tab (located just to the right of the [_**Scene**_](#1a-scene) tab) we can view the [_**Animation(s)**_](#_glossary-a-animation) that are attached to that [_**GameObject**_](#_glossary-g-gameobject)/Animation Controller, and any Animation Parameters that the Animation Controller has as well.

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

Before adding a [_**Tileset**_](#_glossary-t-tileset) to Tiled to build a map, it is best practice to add the art into Unity first, and then use that same art file in Tiled. That way the map refers to the location of the file in our project, and Unity is able to find it.

All of our [_**Tilesets**_](#_glossary-t-tileset) are saved as their own ‘.tsx’ files in the ‘...Assets/Resources/Maps/Tilesets’ folder, so that every map can share them:

| Tileset | What it's for |
|---|---|
| ‘AdventureSet’ | The main set of tiles for our side-scrolling levels |
| ‘Zelda2TheAdventureOfLink-Palace1’ | Placeholder dungeon tiles |
| ‘BlankTile’ | A plain white tile, mostly for painting the SKY layer |
| ‘Gradients’ | Gradients for the sky and backgrounds |
| ‘Objects’ | [Treasure chests](#2l-chests) and [Destruct blocks](#2m-blocks) |
| ‘Items’ | Items lying around in the world |
| ‘#Tools’ | [Start points and portals](#2i-portals) |
| ‘NPCs’, ‘NPCs Children’, ‘NPCs Animals’ | [NPCs](#7-npcs) |
| ‘Enemies’ | [Enemies](#6g-placing) |

_Note: In older versions of this guide, we said that every [_**Tileset**_](#_glossary-t-tileset) had to be embedded into the map. That is no longer the case, and it's actually better not to. When a [_**Tileset**_](#_glossary-t-tileset) is its own file, any change we make to it (an animation, a color, a new object) shows up in every map that uses it. Our older maps still have embedded [_**Tilesets**_](#_glossary-t-tileset) and will continue to work just fine. To switch one over, select it in the Tilesets window, click the 'Replace Tileset' icon at the bottom and choose the file with the same name. Just don't do this with the old ‘NPCs’ and ‘Enemies’ [_**Tilesets**_](#_glossary-t-tileset), since the new ones use different art._

### <a name="2a-adding-a-new-tileset-in-unity"></a> Adding a New Tileset in Unity

This used to be a long and tedious process, but Unity now does nearly all of it for us:

1. Make sure your art is a .png file with 16 x 16 tiles and no spacing between them.
2. Drag it into one of the category folders in ‘...Assets/Resources/Art/Tilesets’, such as ‘Dungeons’, ‘Towns’ or ‘Overworld’.
3. That's it! Unity will move it into a folder of its own, slice it, and create the Tiles.

If you would rather choose the settings yourself, or the tiles are a different size, select 'Window/Tools/Create Tileset From Image' instead. This is also safe to use on a [_**Tileset**_](#_glossary-t-tileset) we already have, as it will only add whatever is missing.

### <a name="2a-adding-a-new-tileset-in-tiled"></a> Adding a New Tileset in Tiled
If the [_**Tileset**_](#_glossary-t-tileset) is already in the list above, all you have to do is select 'Map/Add External Tileset...' in Tiled and choose it.

To create a new one, first find where the artwork is located in our project, then in Tiled select 'File/New/New Tileset...'. There is also a 'New Tileset' icon in the Tilesets window. Choose the art file, make sure the tile size is 16 x 16, leave 'Embed in map' unchecked, and save it in the ‘Maps/Tilesets’ folder with the same name as the art.

### <a name="2a-placing-tiles-in-tiled"></a> Placing Tiles in Tiled
Ensure the ‘Stamp Brush’ tool is the active selected tool, indicated by the stamp icon on the upper portion of the Tiled Toolbar as circled in the Fig below. Also make sure you have the correct Layer you wish to place the Tiles onto selected in the Layers Window, and that you have selected the correct Tile you wish to place in the Tilesets window.

//Add Fig here showing the Stamp Brush circled

### <a name="2a-flipping+rotating-tiles-in-tiled"></a> Flipping/Rotating Tiles in Tiled
Flip a Tile on the x-axis: press the ‘x’ key while using the Stamp Brush tool.

Flip a Tile on the y-axis: press the ‘y’ key while using the Stamp Brush tool.

Rotate a Tile clockwise: press the ‘z’ key while using the Stamp Brush tool.

Rotate a Tile counter-clockwise: press ‘z’ + Shift keys while using the Stamp Brush tool.

### <a name="2a-adding-tile-animations-in-tiled"></a> Adding Tile Animations in Tiled
Adding Tile Animations in Tiled is fairly easy. Select the [_**Tileset**_](#_glossary-t-tileset) in Tiled you want to create the Animation from in the Tilesets window, and at the bottom of the Tilesets window there is an 'Edit Tileset' icon which when clicked will open the [_**Tileset**_](#_glossary-t-tileset) in a new tab in Tiled. From that window, there is a 'Tile Animation Editor' icon which resembles a film camera. Click on that icon which will open up the Tiled Editor Animation window in which you can see the Tiles in the [_**Tileset**_](#_glossary-t-tileset) in the right side of the window and an empty box on the left wise of the window. When you double click on a Tile in the right side of the window, it will appear in the left side of the window and be added to the Tile Animation. You can also adjust the duration of the frame of animation by either clicking to the right of the tile animation frame where the number is and inputting a number, or by tweaking the number in the area above the box with the tile animation frames are. Then to place the tile animation on the map, just place that tile the same way you would any other tile. It will be animated in Tiled as well as in-game.

## <a name="2b-objects"></a> Objects
‘Objects’ in this sense are used to place things on the map that do not have the limitation of being bound to the map by tile size or even placement on the tile grid. This can range from things like simple art elements for example, perhaps an ‘object set’ of trees that vary in size and should not be bound to the map by placing them on specific tiles or tile coordinates. Also, anything which the Player interacts with that might require specific code in order to function as intended ([_**Prefab**_](#_glossary-p-prefab)) will likely also be considered an ‘Object’. For example, Items (both ‘Power Ups’ and ‘Inventory’ type items), or interactive elements in the environment such as doors, switches, etc.,. So, the 'Apple' example we looked at earlier is a good example of an Object in this sense.

### <a name="2b-adding-new-objects-in-unity"></a> Adding New Objects in Unity
Just like Tiles, we should first import the artwork into Unity before creating an Object set in Tiled and placing the Object into the map. However, unlike Tiles, we should save each Object individually rather than saving all of them together into one .png file, they should each have their own .png file essentially.

In order to create the Object in Unity, we essentially just need to create a [_**Prefab(s)**_](#_glossary-p-prefab) for the Object. So first need to import the art for the Object and place it in the appropriate folder, which will be one of the subfolders of the ‘...Assets/Resources/Art/...’ folder, then drag and drop it from the [_**Project**_](#1a-project) tab into the [_**Hierarchy**_](#1a-hierarchy) or [_**Scene**_](#1a-scene) tab, as described in the [Creating Prefabs](#1a-creating-prefabs) section. Once the [_**GameObject**_](#_glossary-g-gameobject) exists in the current [_**Scene**_](#_glossary-s-scene), we can then drag it back from the [_**Hierarchy**_](#1a-hierarchy) or [_**Scene**_](#1a-scene) tab back into the [_**Project**_](#1a-project) tab but instead of putting it into the ‘...Assets/Resources/Art/...’ subfolder where we placed the art, we are going to place it into the corresponding ‘...Assets/Resources/Prefabs/...’ subfolder. Eventually, we will likely add a Sprite Atlas for Items, a Sprite Atlas for aesthetic Objects (such as environmental objects that the Player cannot interact with, etc., but for now this is unnecessary. We can work on this after the project has come together more.

### <a name="2b-adding-an-object-set-in-tiled"></a> Adding an “Object” Set in Tiled
To create an Object set in Tiled, we need to create a new Tileset but in the 'Type' field instead of 'Based on Tileset Image' we need to select 'Collection of Images', and save it in the ‘Maps/Tilesets’ folder along with the others. Object sets should be logically based on types of Objects to some extent where possible. For example, we have an Object set for 'Items' which consists of any Items the Player can interact with. We also have another Object set for '#Tools' which consists of things which serve a purpose for development but shouldn't be apparent or visible to the player themselves, such as entry points, portals, etc.,. 

### <a name="2b-placing-objects-in-tiled"></a> Placing Objects in Tiled
In order to place an Object onto a map, first we need to create an Object Layer by going to the Layer window and selecting the 'New Layer' icon towards the bottom of that area. After we create the Object Layer that we want to place our Objects on, make sure it is selected and then make sure the Object Tileset is selected in the Tilesets window. However, instead of using the 'Stamp Brush' tool, we want to make sure we have the 'Place Tile' tool selected in the Toolbar at the top which is indicated in Fig below. We also want to ensure that we have 'View/Snapping/Snap to Pixels' checked in the Application menu at the Top as indicated in Fig below. Even though we have 'Snap to Pixels' selected, it will base that off fof the center point of the object so if our height or width of the object is an odd number, the snapping will be off by a half pixel, which we can compensate for by padding the art a bit on the sides if desired to have placement exact but doesn't really matter all that much in the big picture.

One thing to keep in mind is that the location and name of the art need to match the location and name of the [_**Prefab**_](#_glossary-p-prefab). For example, ‘Art/Objects/chest.png’ in Tiled becomes the ‘Prefabs/Objects/chest’ [_**Prefab**_](#_glossary-p-prefab) in Unity.

//Add Fig here showing the 'Place Tile' tool
//Add Fig showing Snap to pixels

### <a name="2b-flipping+rotating-objects-in-tiled"></a> Flipping/Rotating Objects in Tiled
Flip an Object on the x-axis: press the ‘x’ key while using the Insert Tile tool.

Flip an Object on the y-axis: press the ‘y’ key while using the Insert Tile tool.

Rotate an Object clockwise: press the ‘z’ key while using the Insert Tile tool.

Rotate an Object counter-clockwise: press ‘z’ + Shift keys while using the Insert Tile tool.

## <a name="2c-layer-properties"></a> Layer Properties

### <a name="2c-layer-opacity-and-color-tint-in-tiled"></a> Layer Opacity and Color Tint in Tiled
In addition to all of the ways we can edit tiles and objects individually, we can also apply certain properties to Layers as well, including Layer Opacity and Color Tint, which is fairly easy to do. Just select the layer in the Layer window, and in the Properties window, we can see several attributes such as 'Name', 'Class' 'Visible', etc.,. If a layer has an 'Opacity' of 1.0, that is full opacity. To adjust it, simply click in the field where the '1.0' is and set it to whatever you like. You can also adjust the Color Tint of the layer similarly, except there it will say 'Not Set' (unless it has been already set to a certain tint, in which case an array of RGBA values will appear here, such as (255, 0, 0) [255] which is a full red tint). To the left of the Tint Color field is a small arrow which when clicked will open the 'Red', 'Green' and 'Blue' fields which can be adjusted as desired. If you want to change how dark or bright the entire level is, use [Map Light](#2k-light), and to change only certain colors, see [Changing Colors](#2j-colors). Both of these give you a lot more control than the Color Tint does. 

### <a name="2c-parallax-scrolling-in-tiled"></a> Parallax Scrolling in Tiled
Just like we can adjust the Layer Opacity and Color Tint in the Layer Properties, we can also set the Parallax X and Parallax Y variables to add a parallax effect to the layer. A higher value than 1.0 will move faster than the camera moves (use this for setting the layer in the foreground) and a lower value than 1.0 will move slower than the camera (use this for setting the layer in the background). At some point, we will also create a standardized method of creating a repeating layer effect for weather effects such as fog, rain, etc., which will repeat over and over from left to right or top to bottom or whatever needed, though at this point is not yet functional. 

### <a name="2c-other-layer-properties-in-tiled"></a> Other Layer Properties in Tiled
We can also set other various properties in the Layer Properties such as 'Name', 'Class', 'Visibility', 'Locked' or 'Horizontal Offset' or 'Vertical Offset', all of which are fairly straight forward and self explanatory. We may devise a way to utilize the 'Class' property to apply certain effects later, though at this point the 'Class' property is essentially pointless. 

## <a name="2d-map-properties"></a> Map Properties
### <a name="2d1-map-properties"></a>Map Properties
In addition to Tile Properties and Layer Properties, we can also set certain properties to the Map itself. The two you'll use the most are the [colors](#2j-colors) and the [light](#2k-light), which each have their own window in the 'Map' menu. You might find some use of altering the 'Parallax Origin' at some point. We also want to make sure that our 'Tile Layer Format' property is set to 'CSV', our 'Tile Render Order' is set to 'Right Down' and our 'Compression Level' is set to -1. You shouldn't use the 'Background Color' property to actually set the background color though because the code that renders the map into Unity doesn't read this value in at this point. Rather you should use the 'SKY' layer and paint the entire layer with the blank white tile from the Blank tileset and alter the 'Color Tint' of the Layer accordingly.

## <a name="2e-layer-names"></a> Layer Names That Do Something
Most layers in Tiled are just for looks, and you can name them whatever makes sense to you (SKY, FOLIAGE, WALL, etc.,). There are a handful of names that the game actually looks for though, and it treats the tiles on those layers differently. They need to be spelled exactly like this, in all caps:

| Layer | What it does |
|---|---|
| `GROUND` | Solid. The hero stands on it and can't walk through it. Walls, floors and anything else that should be solid goes here. |
| `PLATFORM` | One-way platforms. The hero can jump up through them from below and land on top. Holding down and pressing jump drops him through, one platform at a time. |
| `WATER` | Water he can swim in. The water effect is applied automatically, see [Applying Volume Terrain](#4d-volume). |
| `CLIMB` | Vines, ropes and ladders. Press up to grab on, down to climb down from the top, and left/right or jump to let go. It can even lead through solid ground, so a ladder through a floor works fine. |
| `SECRET` | Tiles that hide something. The whole layer disappears once the hero touches it, and covers the area back up when he leaves. Great for hidden rooms. |

The order of the layers in Tiled is also the order they are drawn in-game, so a `SECRET` layer should be towards the top of the list.

## <a name="2f-saving-maps"></a> Saving a Map
This used to be a multi-step process, but now all you have to do is save the map in Tiled. When you save the ‘.tmx’ file, it also exports the ‘.json’ file next to it, and Unity picks that up the next time you click back into Unity. Unity then converts the map into its own compact format, which we call [_**baking**_](#_glossary3-baking), and if there is anything wrong (a missing [_**Prefab**_](#_glossary-p-prefab), a typo in a portal, etc.,) it will tell you in the Console with the name of the map.

If for some reason a map doesn't seem to be updating:
- In Tiled, make sure 'Map/Export To Unity When Saving' is checked.
- In Unity, select 'Window/Tools/Bake All Maps' to force every map to update.

_Note: the 'Export To Unity When Saving' option and all of the color, light and drop tools below come from an extension that lives in the ‘Maps/extensions’ folder. Tiled loads it by itself as long as you open our project file, ‘AdventureGame.tiled-project’, in Tiled. If you don't see these options at the bottom of the 'Map' menu, that is most likely the reason why. Also, whenever the extension itself has been updated, restart Tiled._

## <a name="2g-new-level"></a> Making a New Level
Here is the whole process of making a new level from start to finish:

1. In Tiled, create a new map with a tile size of 16 x 16 and save it in the ‘...Assets/Resources/Maps’ folder. Let's say we named it ‘Forest1’.
2. Add the [_**Tilesets**_](#_glossary-t-tileset) you need with 'Map/Add External Tileset...' and pick them from the ‘Maps/Tilesets’ folder.
3. Paint your layers, and on an Object Layer, place a 'Start' object from the ‘#Tools’ tileset where the hero should begin. Save it.
4. In Unity, select a [_**Scene**_](#_glossary-s-scene) that already works, such as ‘AdventureWaterfall1_TEST’ in the ‘Assets/Scenes’ folder, duplicate it (Ctrl/Cmd + D) and rename the copy to the exact same name as the map, ‘Forest1’. Doing it this way means we already have the camera, the hero and the managers in place.
5. Open the new [_**Scene**_](#_glossary-s-scene), delete any characters or items left over from the level you copied, save it and press play.
6. To give the level a proper name in-game (so that the game says something like "ENTER BENTLEY FOREST?" rather than "ENTER FOREST1?"), select 'Window/Tools/Level Names', type in the name of the [_**Scene**_](#_glossary-s-scene) and what it should be called, then click 'Save'.

## <a name="2h-day-night"></a> Day & Night Versions of a Level
Side-scrolling levels can have two versions of the same map, one for daytime and one for night. All you have to do is save two maps in Tiled and end their names with ‘_DAY’ and ‘_NIGHT’, for example ‘Town1E_DAY’ and ‘Town1E_NIGHT’. We still only need the one [_**Scene**_](#_glossary-s-scene) in Unity, named ‘Town1E’. The game picks the right map based on the in-game time, night being from 8 PM to 6 AM.

The easiest way to do this is to finish the day version first, then use 'Save As' in Tiled to create the night version, and change the light, the NPCs, and anything else that should be different. If only one of the two exists, it just gets used all the time, so there's no harm in only having a day version to begin with. Things like chests are remembered between the two, so opening a chest during the day means it is also open at night, as long as the night map was made as a copy of the day map.

The overworld doesn't need two versions, it gets darker and lighter by itself as time passes. See [Light Settings](#9b-light-settings) for that.

## <a name="2i-portals"></a> Start Points & Portals
These are all in the ‘#Tools’ tileset and are placed on an Object Layer. The player never sees them.

- **Start** — where the hero appears if nothing else decides it for him. Every level should have one.
- **Portal** — takes the hero to a side-scrolling level.
- **OverworldPortal** — takes the hero to an overworld map.
- **End** — only for testing. It stops the game when the hero touches it.

To tell a portal where to go, select it and add these as Custom Properties (the '+' icon at the bottom of the Properties window):

| Property | Type | What it does |
|---|---|---|
| `Destination` | string | The name of the [_**Scene**_](#_glossary-s-scene) to go to, such as `Town1E`. Don't include _DAY or _NIGHT. |
| `Direction` | string | Which way the hero faces when he arrives: `Left`, `Right`, `Up` or `Down`. |
| `PortalX`, `PortalY` | float | Exactly where he arrives, using Unity's coordinates. Leave both out and he arrives at the 'Start' object instead. |
| `TransportOnContact` | bool | Checked, he goes through as soon as he touches it. Otherwise the game asks first, such as "ENTER TOWN1E?". |
| `PortalID` | int | Just a number for our own reference. |

An easy way to find the right `PortalX` and `PortalY` is to turn on 'Show Position and FPS' in the [debug menu](#11a-debug-menu), walk the hero to where you want him to arrive, and write down the numbers.

You don't have to worry about adding the destination to the Build Settings, Unity does that by itself when the map is saved. If there's no [_**Scene**_](#_glossary-s-scene) with that name, you'll get a warning in the Console, which is usually just a typo.

## <a name="2j-colors"></a> Changing Colors (Color Groups)
This is one of the more useful things we've added. Rather than making a whole new [_**Tileset**_](#_glossary-t-tileset) just to have an autumn forest or a grey dungeon, we can reuse the same art and change the colors directly in Tiled. The original art files are never touched, only the numbers are saved.

At the bottom of the 'Map' menu in Tiled you'll find:

- **Edit Map Colors** — the whole map.
- **Edit Layer Colors** — only the layer you have selected.
- **Edit Tileset Colors** — every map that uses that tileset, so be careful with this one.
- **Edit Tile Colors** — only the tile you have selected in the Tilesets window.
- **Edit Character Colors** — only the NPCs, enemies or bosses you have selected on the map.

All of them open the same kind of window. It collects every color being used and lets us sort them into four groups: **Primary**, **Secondary**, **Primary Accent** and **Secondary Accent**, which are the same four groups the player picks from in the Character Creator. Each group has its own Hue, Saturation and Value sliders. For example, if we want to turn the grass orange but leave the dirt alone, we'd put the greens in one group and only move the sliders for that group.

1. Click 'Suggest groups' and it will sort the colors for you, which gets you most of the way there.
2. Each color shows the number of the group it's in. If one ended up in the wrong group, choose the right group from the drop down menu at the top and then click on the color.
3. Move the sliders. The map updates as you do so.
4. Click 'Apply' and save the map.

These all stack on top of each other, so a layer's colors are added on top of the map's colors. There is a matching 'Clear' option for each of them in the same menu if you want to go back to the original colors, and 'Map/Color Preview' turns the preview on and off.

_Note: Tiled can't draw a single character in different colors, so when using 'Edit Character Colors' they will look the same as before on the map. The window shows a preview of how they will actually look in-game._

There is also a similar window in Unity, 'Window/Tools/Map Colors', which does the same thing with a picture of the whole map, but it is completely optional.

## <a name="2k-light"></a> Map Light
To make a whole level darker, brighter or tinted (night time, a cave, a sunny day, etc.,), use 'Map/Edit Map Light' in Tiled. 100% is as drawn, somewhere around 40% works for night, and 130% feels like a sunny day. You can also pick a color for the light, so a bluish light for night or an orange one for sunset.

You'll see the light on the map in Tiled as well. If it's too dark to work on, just turn off 'Map/Preview Map Light', which only changes what you see in Tiled.

In a dark level, the hero's lantern and anything else that gives off light (like a campfire) will light up the area around them, and bring back the original colors of whatever is there.

## <a name="2l-chests"></a> Treasure Chests
Place the chest from the ‘Objects’ tileset on an Object Layer, and tell it what's inside using Custom Properties:

| Property | Type | What it does |
|---|---|---|
| `Item` | string | The ID of an item, such as `pickled_beets`. See [Creating a New Item](#8a-new-item). |
| `Count` | int | How many of them. 1 if you leave it out. |
| `Coins` | int | How many coins are inside. |
| `Power` | string | Gear or a power that the hero keeps for good, such as `whip` or `destruct`. The full list is in [Gear & Powers](#5e-gear). |

You can use more than one of these on the same chest. Once a chest has been opened, it stays open for the rest of the game.

## <a name="2m-blocks"></a> Destruct Blocks
These are the 16 x 16 blocks that the hero can only break once he has found the Destruct power. They're in the ‘Objects’ tileset too. Turn on 'View/Snapping/Snap to Grid' while placing them so that they line up with the tiles.

Before he has the power, his sword does nothing to them, which makes them useful for blocking off an area until later. Once he has it, one hit with the sword and the block bursts into pieces. Broken blocks stay broken, though this can be changed with the 'Stays Broken' field on the [_**Prefab**_](#_glossary-p-prefab). The current art is only a placeholder, so feel free to draw over ‘Art/Objects/destruct_block.png’, just keep it 16 x 16.

## <a name="2n-worlds"></a> Worlds (Really Big Maps)
For something as large as the overworld, it's much easier to work on several smaller maps than on one giant one. Tiled has a feature for this called a [_**World**_](#_glossary3-world), which places several maps next to each other. The game only loads the maps close to the hero, so a World can be as big as we want.

1. In Tiled, select 'World/New World...' and save it in the ‘Maps’ folder with the same name as the [_**Scene**_](#_glossary-s-scene), for example ‘Overworld1.world’.
2. Open one of your maps, select the 'World Tool' in the Toolbar and click 'Add the current map to a world'.
3. Use 'Add another map to the current world' for each of the other maps, and drag them into place. They shouldn't overlap, and should line up with the 16 pixel grid.
4. Select 'World/Save World'.

Keep the layer names the same in all of the maps in a World, and give each map its own unique name. A good size for each map is around 128 to 256 tiles wide.

---

# <a name="7-npcs"></a> NPCs
An [_**NPC**_](#_glossary2-npc) used to take quite a bit of work to set up, since each one needed its own [_**Prefab**_](#_glossary-p-prefab), [_**Animations**_](#_glossary-a-animation) and Animation Controller. Now we can just place them in Tiled and Unity will take care of the rest.

## <a name="7a-placing"></a> Placing an NPC in Tiled
1. Use one of the NPC tilesets in ‘Maps/Tilesets’: ‘NPCs’, ‘NPCs Children’ or ‘NPCs Animals’.
2. On an Object Layer, place the NPC you want with the 'Insert Tile' tool.
3. In the Properties window, type who they are in the 'Name' field, such as ‘Tobin’.
4. Save the map.

That's it! The name is what matters here. If there is already a [_**Prefab**_](#_glossary-p-prefab) called ‘Tobin’ anywhere in the ‘Prefabs/NPCs’ folder, that's who will show up. If there isn't, Unity will create one, along with a starter conversation in the ‘Resources/Dialogue Trees’ folder that you can then open in the [Dialogue Tree Editor](#3-dialogue-tree-editor). Once a [_**Prefab**_](#_glossary-p-prefab) exists it is never overwritten, so it's safe to make changes to it.

A few other things to know:
- If you leave the name blank, they will just be a passerby who walks around and has nothing to say.
- Use the same name for the same person in the _DAY and _NIGHT maps.
- All of our character art faces left. To make them face right, press ‘x’ to flip them.
- If an NPC was already placed directly in the Unity [_**Scene**_](#_glossary-s-scene), delete them from there before placing them in Tiled, otherwise there will be two of them.

## <a name="7b-walking"></a> Walking Around
These are optional Custom Properties you can add to an NPC (or an enemy) on the map:

| Property | Type | What it does |
|---|---|---|
| `walks` | bool | Whether they walk around or stand still |
| `speed` | float | How fast, in pixels per second |
| `walkTime` | float | How many seconds they walk before stopping |
| `waitTime` | float | How many seconds they stand still before walking again |

## <a name="7c-art"></a> Adding New NPC Art
Every NPC that looks the same shares the same [_**Animations**_](#_glossary-a-animation), regardless of their name. All we need is:

- **One picture** of them standing, in the ‘npcs.png’ file.
- **A walking sprite sheet** in the ‘Art/NPCs’ folder, with all of the frames in one row, each the same size as the picture.

Unity compares the picture to the sprite sheets to find the right one, even when the colors are different. So if you want to recolor an existing character, you only have to draw the one standing picture and add it to ‘npcs.png’. If there is no matching sprite sheet yet, they will just stand still until you add one.

If Unity can't figure out which sprite sheet to use, you can tell it by adding a property called `art` to the tile in the tileset, with the name of the sprite sheet, such as `man2`. You can also use `walkFrames` and `idleFrames` to choose which frames to use (counting from 0, for example `0-8`), and `fps` for the speed.

If all you need is different colors for one person, you don't have to draw anything at all, just use [Edit Character Colors](#2j-colors).

## <a name="7d-hostile"></a> NPC Attributes
Each NPC has their own [_**data asset**_](#_glossary3-dataasset) in the ‘Resources/Data/Characters/NPCs’ folder with their HP, attack, defense, etc.,. This only really matters if they can become hostile. The 'Exp' field is how much experience the hero gets for defeating them, which he will only get if they were hostile at the time.

## <a name="7e-inns"></a> Innkeepers & Campsites
To turn an NPC into an innkeeper, open their [_**Prefab**_](#_glossary-p-prefab), remove the **NPCInteraction** [_**Component**_](#_glossary-c-component) and add **Innkeeper** in its place (if both are there, they will both respond to the same button). Then fill in:

- **Inn Name** — shown on the save file. Give each inn its own name.
- **Price** — how many coins a night costs.
- **First Night Free** — the very first stay at this inn costs nothing. We use this for the first town.
- **Wake Hour** — what time the hero wakes up.

For a campsite, there is a ‘Campfire’ [_**Prefab**_](#_glossary-p-prefab) in the ‘Prefabs/Utility’ folder that can be dragged into the [_**Scene**_](#_glossary-s-scene). Camping is free, but only refills endurance and stamina unless you check **Restore All**.

---

# <a name="3-dialogue-tree-editor"></a> Dialogue Tree Editor

The Dialogue Tree Editor is a custom window built right into Unity for writing conversations. Instead of editing text in a script or a spreadsheet, you lay out a conversation visually as a flowchart — boxes of dialogue connected by lines, with branching player choices. This is probably the tool you'll spend the most time in when writing the story, so it's worth getting comfortable with.

## <a name="3a-opening"></a> Opening the Editor

Open the editor from the Application menu at the top of Unity. Select 'Window/Tools/Dialogue Tree Editor'. This opens the editor in its own window, which you can dock anywhere in the Unity layout just like the [_**Scene**_](#1a-scene) or [_**Inspector**_](#1a-inspector) tabs.

//Add Fig here showing the menu entry to open the Dialogue Tree Editor

## <a name="3b-anatomy"></a> Anatomy of the Editor Window

The window is split into two areas. The large area on the left is the **graph** — this is your canvas where the conversation is laid out. The panel on the right (about a third of the window) is where all the buttons, settings, and properties live.

<a name="Fig3.1"></a>
//Add Fig here showing the full editor window with the graph on the left and panel on the right
_<p align="center">Fig 3.1 - The Dialogue Tree Editor</p>_

In the graph you'll see two kinds of boxes, which we call [_**Nodes**_](#_glossary2-node):

- **Dialogue Nodes** (red header) — a single thing a character says.
- **Dialogue Options** (teal header) — a choice the player can pick in response.

The very first Dialogue Node in a conversation is the **Root** (orange header) — it's where the conversation begins.

Moving around the graph works like you'd expect from Tiled or any map tool:
- **Pan**: hold the middle mouse button (or Alt + drag) and move the mouse.
- **Zoom**: scroll the mouse wheel, or use the ⊖ / ⊕ buttons.
- **Select** a node: click it. The right panel then shows that node's properties.

The right panel is organized into labelled sections — **History** (undo/redo), **Tree Operations** (new/load/save), **Nodes & Connections** (adding and linking boxes), **Tree Settings**, **Layout Spacing**, and the **Node Properties** for whatever you've selected.

## <a name="3c-building"></a> Building a Conversation

To start a fresh conversation, click **New Tree** in the **Tree Operations** section. You'll get a single Root node to begin from.

To add more to the conversation, use the two buttons in the **Nodes & Connections** section:
- **Add Dialogue Node** — adds a new line of speech.
- **Add Dialogue Option** — adds a new player choice.

When you select a Dialogue Node, the **Node Properties** section on the right lets you type the **Dialogue Text** (what the character actually says). When you select a Dialogue Option, you type the **Option Text** (what the player chooses).

If the layout gets messy as you add boxes, click the **Layout** button and the editor will automatically arrange everything into a tidy top-to-bottom flow. The **Layout Spacing** section has two sliders — **Horizontal Gap** and **Vertical Gap** — that control how much breathing room there is between boxes when you auto-arrange.

## <a name="3d-connecting"></a> Connecting Nodes & Options

A conversation is just boxes connected by lines. The lines show the flow: which line of dialogue leads to which, and which choices branch off where. There are a few simple rules the editor enforces so you can't make an invalid conversation:

- A Dialogue Node can lead **either** straight to another Dialogue Node (a continuing line of speech) **or** to a set of Dialogue Options (giving the player a choice) — but not both at once.
- A Dialogue Option always leads to another Dialogue Node (the response to that choice).

To connect two boxes, select the box you want to connect **from**, then click the **Connect Node** button (there's one in the right panel and one in the toolbar at the top of the graph — they do the same thing). A line will appear following your cursor. Then click the box you want to connect **to**, and the connection is made. To remove a connection, select a box and use **Disconnect Node**.

There's a limit on how many Options a single Node can offer, set by the **Max Options Per Node** slider in **Tree Settings** (default is a handful — raise it if a moment in the story needs more choices).

//Add Fig here showing a connection line being drawn between two nodes

## <a name="3e-character"></a> Character Names & Portraits

Every conversation can show a character's name and a portrait image next to the dialogue. There are a few layers to how this is decided, which sounds more complicated than it is. Think of it as "most specific wins":

- **Per-node**: an individual Dialogue Node can override the portrait (the **Icon Override** field in Node Properties). This is handy if a character's expression changes mid-conversation — a happy portrait on one line, an angry one on the next.
- **Per-tree**: in **Tree Settings**, the **Default Character Name** and **Default Portrait Icon** apply to the whole conversation. Setting a Default Character Name here is a nice way to give a character a temporary nickname just for one conversation.
- **From the NPC**: if you leave the above blank, the name and portrait fall back to whatever is set on the [_**NPC**_](#_glossary2-npc) itself (more on that in [Putting a Conversation on an NPC](#3h-npc)).

So in the common case you don't set any of this in the editor at all — you just let it pull from the NPC. You only fill in names and portraits here when you want to override the default for a specific conversation or a specific line.

## <a name="3f-quest-events"></a> Quest Events on Nodes

This is how the story actually _does_ things. Any Dialogue Node or Dialogue Option can carry **Quest Events** — instructions that fire when the player reaches that node or picks that option. Right now the two main events are **Start Quest** and **Complete Quest**.

When you select a node or option, scroll the Node Properties to the **Quest Events** section and click **+ Add Quest Event**. You'll get a dropdown to pick the event type (start or complete) and a field to pick which quest it affects.

If a [_**Quest Database**_](#_glossary2-questdb) exists in the project, the quest field becomes a convenient dropdown list of all defined quests. If there isn't one yet, you'll get a plain text field to type a quest ID into, plus a **Create Quest Database…** button that makes one for you.

A practical example: on the Dialogue Option where the player says "Yes, I'll help you," you'd add a **Start Quest** event pointing at the relevant quest. On the Node where the quest-giver says "You did it, thank you!", you'd add a **Complete Quest** event. That's the entire loop — no code.

//Add Fig here showing the Quest Events section with the dropdown

## <a name="3i-quests"></a> Creating a Quest

Before a conversation can start or complete a quest, the quest itself has to exist. Open the Quest Editor by selecting 'Window/Tools/Quest Editor' and click '+ Add Quest'. Each quest has:

- **Quest ID** — a short name the game uses for it, such as `herb_delivery`. Avoid changing this later, since conversations refer to it.
- **Name** and **Description** — what the player sees.
- **Repeatable** — whether it can be done more than once.
- **Objectives** — the steps to complete it. Each one has a type:
  - **Talk** — completed by a Quest Event in a conversation.
  - **Collect Item** — pick up a certain number of an item.
  - **Kill Enemy** — defeat a certain number of an enemy.
  - **Reach Location** — get to a certain place.
  - **Custom** — something that needs its own code.

An objective can be optional (uncheck 'Required for completion'), and it can also be locked until another objective is finished.

If the quest is part of the main story, also select the ‘QuestDatabase’ asset in the ‘Resources/Data’ folder and check 'Is Main Quest' for it in the [_**Inspector**_](#1a-inspector). The percentage shown on each save file is based on how much of the main quests have been completed.

## <a name="3g-saving"></a> Saving & Loading Dialogue Trees

Conversations are saved as **.json** files, the same format Tiled uses for maps, so they're easy to keep track of. Use **Save** (or **Save As…**) in the **Tree Operations** section. Save your dialogue files into the `Assets/Resources/Dialogue Trees` folder so the game can find and load them.

The editor warns you with a small "● Unsaved changes" note when you have work that hasn't been saved yet, and it'll prompt you if you try to close with unsaved changes. Standard shortcuts work too — Ctrl+S to save, Ctrl+Z / Ctrl+Y to undo and redo.

## <a name="3h-npc"></a> Putting a Conversation on an NPC

If the NPC was [placed in Tiled](#7a-placing), all of this is already done for you. Unity creates their conversation and attaches it to them, so you just have to open it from the ‘Dialogue Trees’ folder and start writing. The rest of this section is for doing it by hand, or for changing which conversation they use.

Once a conversation is saved, you attach it to a character in the world. An [_**NPC**_](#_glossary2-npc) [_**GameObject**_](#_glossary-g-gameobject) has three relevant [_**Components**_](#_glossary-c-component):

- **NPC** — holds the character's canonical **Character Name** and **Character Icon** (portrait). These are the fallback values the Dialogue Editor uses when a conversation doesn't override them.
- **NPCDialogue** — has a **Dialogue Tree Json** field. Drag your saved `.json` conversation file from the [_**Project**_](#1a-project) tab into this field.
- **NPCInteraction** — lets the hero talk to them with the Interact button. It needs a trigger collider, which is how close he has to be.

That's it — the NPC now has that conversation. Because the name and portrait live on the NPC, you can reuse the same dialogue file logic across characters and let each one supply its own identity.

A nice detail worth knowing: the **NPC** component also has an **Is Hostile** checkbox. An NPC can be peaceful (gives dialogue) or hostile (behaves like an enemy and can be hit), and this can even be flipped during the game — for instance, a friendly character who turns against the player partway through a quest.

---

# <a name="8-items"></a> Items & Drops
## <a name="8a-new-item"></a> Creating a New Item
Earlier we used an Apple as an example of how to create a [_**Prefab**_](#_glossary-p-prefab). That is still how it works, except that we no longer need to write a new script for each item. What an item is and what it does is now stored in its own [_**data asset**_](#_glossary3-dataasset), and all of the items share the same script, called **WorldItem**.

1. In the [_**Project**_](#1a-project) tab, go to the ‘Resources/Items’ folder, right click and select 'Create/Game/Item Data'.
2. Fill in the fields in the [_**Inspector**_](#1a-inspector):
   - **Item Id** — the name the game uses for it, such as `pickled_beets`. This is also what you type into a chest in Tiled. Don't change it later, because the save files use it.
   - **Display Name** and **Article** — what the player sees when they find one, such as "A JAR OF" and "PICKLED BEETS".
   - **Description** — the flavor text.
   - **Icon** — the picture.
   - **Category** — Food, Medicine, Key Item, etc.,. This decides which page of the inventory it goes on.
3. Click 'Add Effect' to choose what it does, such as restoring HP or curing poison. You can add as many as you like, and it will write out what the item does for the player by itself.
4. If the item goes in a chest, you're done!
5. If the item should be lying around in the world, it also needs a [_**Prefab**_](#_glossary-p-prefab) with the art, a trigger collider and the **WorldItem** [_**Component**_](#_glossary-c-component), with your new item in its 'Item' field. The easiest way to do this is to duplicate ‘apple_red’ in the ‘Prefabs/Items/Drops’ folder and change the sprite and the item.

If **Consume On Contact** is checked, the item is used as soon as the hero touches it, like a heart. If it isn't, it goes into the inventory.

_Note: the inventory menu has a specific spot for each food and medicine, so a brand new one also has to be added there. See [Inventory Layout](#10b-inventory)._

## <a name="8b-drops"></a> What Enemies Drop
There are two ways to choose what an enemy drops when it's defeated:

- **One specific enemy**: select it in Tiled and use 'Map/Edit Drops'. You can choose up to four items, how many of each, and the chance of each one. Select several enemies first to change them all at once.
- **Every enemy of that kind**: in Unity, type it into the 'Drops' field of its [_**data asset**_](#_glossary3-dataasset) in the ‘Resources/Data/Characters’ folder.

It's written like this: `coin x3, apple_red 50%`, which means 3 coins every time, and a red apple half of the time. Type `none` if it shouldn't drop anything. If an enemy has its own drops from Tiled, those are used instead of the ones for its kind.

_Drops disappear if the hero leaves the level without picking them up, so never use a drop for something the player needs in order to finish the game. Use a chest for that instead._

---

# <a name="4-terrain"></a> Terrain Effects

Terrain effects change how the player moves through different parts of the world — sliding on ice, slogging through sand, swimming in water, sinking in quicksand. The whole system is data-driven, which means you create a little settings asset for each kind of terrain and then apply it wherever you want, without writing code.

## <a name="4a-surface-vs-volume"></a> Surface Terrain vs. Volume Terrain

There are two flavors of terrain, and the difference matters:

- **Surface terrain** is something the player walks **on top of** — like an icy floor or a sandy path. The effect happens because the player is standing on that surface.
- **Volume terrain** is a space the player moves **through** — like a body of water or a pit of quicksand. The effect happens because the player is inside that area.

Water is the clearest example of why we need both: a lake isn't a floor you stand on, it's a volume you're submerged in. Walking on ice is the opposite — it's purely about the surface under your feet. Pick the flavor that matches how the terrain works in reality.

## <a name="4b-creating-modifier"></a> Creating a Terrain Modifier

Both flavors share the same settings asset, called a [_**Terrain Modifier**_](#_glossary2-terrainmod). To make one, right-click in the [_**Project**_](#1a-project) tab and choose **Create ▸ Game ▸ Terrain Modifiers**. Give it a clear name like "Ice", "Sand", or "Water".

Select the new asset and the [_**Inspector**_](#1a-inspector) shows all its settings. The main ones, in plain terms:

- **Speed Multiplier** — how fast the player moves. `1` is normal, below `1` is slower (mud, water), above `1` is faster.
- **Friction Multiplier** — how quickly the player stops. Very low (like `0.04`) gives slippery ice; higher than `1` makes them stop on a dime (sticky sand).
- **Jump Multiplier** — how high the player can jump here. `1` is normal, lower means stunted jumps (sand, water), higher means a boost (a springy surface).
- **Fall Gravity Multiplier** — how floaty falling feels. Below `1` makes the player drift down gently (good for water).

For volume terrain specifically, there are a few extra settings:

- **Volume Gravity Scale** — makes the _entire_ jump/fall arc floaty, not just the falling part. Great for the underwater feel.
- **Continuous Downforce** — a constant downward pull. Use this for quicksand that slowly sucks the player down.
- **Infinite Jump** — lets the player "swim" by jumping endlessly while inside the volume (see [Swimming](#4e-swimming)).
- **Is Lethal** / **Lethal Delay** — if the player stays in this volume too long, it kills them. The delay is how many seconds they have. Leave the death clock generous for water (so it acts like a future oxygen meter) or short for something nasty like lava.

You don't have to understand every slider — start from one of the common setups below and nudge values until it feels right.

| Terrain | Speed | Friction | Jump | Notes |
|---|---|---|---|---|
| Ice | 1 | 0.04 | 1 | very slippery |
| Sand | 0.65 | 1.8 | 0.8 | slow, short jumps |
| Shallow water | 0.55 | 1 | 0.75 | floaty, set Volume Gravity Scale ~0.4 |
| Quicksand | 0.3 | 1 | 0.45 | set Continuous Downforce ~250, Is Lethal on |

## <a name="4c-surface"></a> Applying Surface Terrain

For a surface like ice or sand, add a **TerrainType** [_**Component**_](#_glossary-c-component) to the ground object the player walks on, and drag your Terrain Modifier asset into its **Modifiers** field. That's all — when the player stands on it, the effect applies, and when they step off, it stops.

## <a name="4d-volume"></a> Applying Volume Terrain (Water, Quicksand)

Water in Tiled is the easy one. Any tiles on a layer named `WATER` automatically use the ‘WATER’ modifier in the ‘Resources/Terrain’ folder, so there's nothing to set up. The steps below are for everything else, such as quicksand, or water that should behave differently from the rest.

For other volumes, the setup is a little different because we're describing an _area_, not a floor. The simplest reliable approach:

1. Create an empty [_**GameObject**_](#_glossary-g-gameobject) over the water area.
2. Add a **BoxCollider2D** [_**Component**_](#_glossary-c-component) and size it to cover the water. Check its **Is Trigger** box.
3. Add a **TerrainVolume** [_**Component**_](#_glossary-c-component) and drag your water Terrain Modifier into its **Modifiers** field.

Make sure the GameObject is on the **Trigger** layer (the project uses this layer for these "you're inside an area" checks). That's the whole setup — when the player enters the box, the water effect kicks in; when they leave, it stops.

> **A note on water tiles and collision:** water tiles are often very transparent, and Unity sometimes can't build collision for very transparent art. The map-loading code already handles this automatically by filling in a full-tile collision shape when needed, so you don't have to do anything special — but if you ever notice a water area that the player passes through with no effect at all, that's the kind of thing to flag.

//Add Fig here showing a BoxCollider2D trigger sized over a water area with the TerrainVolume component

## <a name="4e-swimming"></a> Swimming

To make water swimmable rather than just slow, turn on **Infinite Jump** in the water's Terrain Modifier. This lets the player press jump repeatedly to "stroke" upward through the water instead of being limited to a fixed number of jumps. Pair it with a low **Jump Multiplier** (around `0.5`) so each stroke is a small push, and a low **Volume Gravity Scale** (around `0.3`) so they gently sink between strokes. The result reads like swimming. Swim animations will be added later; for now it's about the movement feel.

---

# <a name="5-player-abilities"></a> The Player

This section covers what the hero can do, and what each of his items and abilities is for.

## <a name="5-controls"></a> Controls
These are the default controls. Everything on this list can be changed by the player in 'Options/Change Controls'.

| Action | Keyboard / Mouse | Gamepad |
|---|---|---|
| Move | W, A, S, D | Left stick |
| Jump | Space | A (bottom button) |
| Attack | Left mouse button | B (right button) |
| Interact | J | X (left button) |
| Guard / Focus | M | Right shoulder |
| Strafe | 1 | Left trigger |
| Aim | K | Left shoulder |
| Shoot | L | Right trigger |
| Inventory | P | Select |
| Pause | Enter | Start |

In menus, 'Interact' is also the button to confirm, and Escape (or the right button on a gamepad) goes back.

## <a name="5a-how"></a> How Abilities Work
The hero always has his sword and shield. Everything else has to be found, usually in a [chest](#2l-chests) with the `Power` property. Once he has something it is his for good, and is saved along with the rest of his progress.

- One hand holds the **sword** or the **whip**, and the Attack button uses whichever one is equipped.
- The other hand holds the **shield** or the **lantern**, and the Guard button uses whichever one of those is equipped.
- The **bow** is always ready as soon as he has it, and doesn't need to be equipped.

The player chooses what to equip from the inventory. If the hero is left-handed, everything is simply switched around.

## <a name="5e-gear"></a> Gear & Powers
These are the names to use for the `Power` property of a chest:

| Name | What it does |
|---|---|
| `lantern` | Lights up the area around him. Hold Guard to focus it and see farther. |
| `whip` | A weapon that can also swing from [_**Hook Points**_](#5d-hookpoints). |
| `bow` | Shoots arrows, as long as he has some. |
| `fishing_rod` | Shows up in the inventory, but doesn't do anything yet. |
| `high_jump` | Jumps one tile (16 pixels) higher. |
| `double_jump` | Can jump again in mid-air. |
| `destruct` | Breaks [Destruct blocks](#2m-blocks) with the sword. |
| `super_destruct` | Meant for a stronger kind of block, which we haven't made yet. |
| `fire_slash`, `volley_slash` | Spells that will use MP. He can find them, but they don't do anything yet. |

The first spell the hero finds also adds 20 to his maximum MP.

## <a name="5f-shield"></a> The Shield
Holding Guard raises the shield, which blocks attacks from the front. While standing it only covers his upper half, so something crawling along the floor can still get under it. Ducking raises the shield by itself and covers all of him.

If the attacker is heavier than the hero, he'll still get pushed back a bit. If it isn't, the attacker is turned around instead. The weight of a character is the 'Mass' field on the Rigidbody2D of its [_**Prefab**_](#_glossary-p-prefab). The hero is 150, a scuttler is 90 and a landlouse is only 5.

Holding Strafe keeps him facing the same way while he moves, so he can back away from something without turning his back to it.

## <a name="5g-stamina"></a> Stamina & Endurance
These two share the same yellow bar, so it's worth explaining the difference:

- **Stamina** is used up by attacking, jumping, etc., and fills back up quickly. If he runs out, the bar blinks and for a moment he can't attack or jump.
- **Endurance** is used up by traveling on the overworld, about one point for every tile. It's also the most stamina he can have, so a long journey means a shorter stamina bar in the next level.

Resting at an inn or a campsite refills his endurance. If it reaches 0 on the overworld, he passes out and wakes up at the last place he rested.

## <a name="5h-leveling"></a> Leveling Up
Defeating enemies gives the hero experience, and with enough of it he gains a level (up to level 99). The LEVEL UP menu then lets the player choose what to improve. Each point adds 2 to HP, MP or endurance, or 1 to attack or defense.

They don't have to choose right away. Pressing the cancel button closes the menu and keeps the point for later, and they can stack up as many as they want. As long as there are points to spend, there will be a 'LEVEL UP' option on the status page of the inventory.

All of the numbers for this are in one place, the ‘Hero’ [_**data asset**_](#_glossary3-dataasset) in the ‘Resources/Data/Characters’ folder:
- His attributes at the beginning of the game.
- How much each point adds.
- How much MP the first spell adds.
- How much experience each level takes. You can type in each level by hand, or fill them all in at once by choosing how much level 2 takes and how much more each level after that should add.

## <a name="5b-whip"></a> The Whip / Hookshot

The whip is a short-reach weapon that doubles as a grappling tool. It reaches about two to three tiles in front of the player. Its real trick is latching onto special [_**Hook Points**_](#5d-hookpoints) in the world and letting the player swing across gaps too wide to jump.

The **WhipAbility** component has settings worth knowing:
- **Max Whip Length** — how far it reaches (in pixels; one tile is 16).
- **Min Hook Length** — the whip won't grab a hook closer than this, which stops awkward tiny swings.
- **Origin Height** — how high up the whip emits from (so it comes from the hand, not the feet).
- **Pump Force** / **Max Swing Angle** — how much the player can build a swing by tapping left/right while hanging, and how far the swing can go.

The whip is used with the Attack button while it's equipped. It goes straight ahead, or diagonally up if the player is holding up, so they can reach hooks above them. Once latched, holding the button and pressing left/right pumps the swing higher, and releasing launches the player off in the direction they're swinging.

> The visible "rope" is currently drawn as a simple line for testing. It'll be replaced with proper whip animations later, so don't worry about how the line itself looks.

## <a name="5c-bow"></a> The Bow & Arrow

The bow fires arrows and requires the player to have both a bow _and_ arrows. Holding Aim takes out the bow, and pressing Shoot while aiming fires an arrow. Regular arrows and fire arrows can be switched from the inventory. The **BowAbility** component fires an **Arrow** [_**Prefab**_](#_glossary-p-prefab) each time.

The player can shoot straight ahead (left or right) or diagonally upward. Straight shots fly level and fast; diagonal shots arc through the air like a real arrow. Useful settings:
- **Arrow Speed** — how fast arrows travel.
- **Arc Intensity** — how far diagonal shots carry before gravity pulls them down. Higher gives a flatter, longer arc.
- **Spawn Offset** — where on the player the arrow appears (set the Y to roughly bow height so arrows don't come out of the player's feet).
- **Fire Cooldown** — minimum time between shots.

To make an arrow, you create an Arrow Prefab: a [_**GameObject**_](#_glossary-g-gameobject) with an arrow **Sprite**, a small trigger collider, a Rigidbody2D, and the **Arrow** component. Then drag that prefab into the BowAbility's **Arrow Prefab** field. Anyone comfortable making a simple prefab (covered in [Creating Prefabs](#1a-creating-prefabs)) can build new projectile types this way.

## <a name="5d-hookpoints"></a> Hook Points

A Hook Point is a spot in the world the whip can grab. To make one, create a small [_**GameObject**_](#_glossary-g-gameobject) (a 2×2 or 3×3 pixel sprite works) with a small circular trigger collider and the **HookPoint** [_**Component**_](#_glossary-c-component), placed on the **Trigger** layer. You'll typically place these as Objects in Tiled, the same way you place other interactive Objects (see [Placing Objects in Tiled](#2b-placing-objects-in-tiled)).

Hook Points gently pulse on their own to catch the player's eye, and brighten when the player aims the whip at them, so it's clear where the player can swing from. Place them thoughtfully across gaps — a hook that's higher up gives a wider, more natural-looking swing than one placed low.

//Add Fig here showing a hook point placed over a gap with a swing arc illustrated

---

# <a name="6-enemy-behaviors"></a> Enemy Behaviors

Enemies are built out of small, mix-and-match [_**Component(s)**_](#_glossary-c-component) called **behaviors**. Rather than one big "enemy brain" script, each behavior does one thing — patrol, jump, see the player, chase, shoot, and so on. You build an enemy's personality by adding the behaviors you want to its [_**Prefab**_](#_glossary-p-prefab). A timid creature might get Patrol + Sight + Flee; an aggressive one might get Patrol + Sight + Chase + ContactDamage.

This is the same modular philosophy as the player abilities — small pieces you combine, so we can create lots of enemy variety without writing new code each time.

## <a name="6g-placing"></a> Placing Enemies & Bosses in Tiled
Placing an enemy works just like placing an NPC. Use the ‘Enemies’ tileset in ‘Maps/Tilesets’, place the enemy on an Object Layer, and save the map. Each picture in the tileset matches a [_**Prefab**_](#_glossary-p-prefab), so ‘landlouse_0.png’ becomes the ‘Landlouse’ [_**Prefab**_](#_glossary-p-prefab) in the ‘Prefabs/Enemies’ folder.

You can also use the `walks`, `speed`, `walkTime` and `waitTime` properties described in [Walking Around](#7b-walking), choose [what it drops](#8b-drops), and give it [different colors](#2j-colors).

Regular enemies come back after one in-game day has passed. Bosses go in the ‘Art/Bosses’ and ‘Prefabs/Bosses’ folders instead, work the same way, and once they are defeated they stay that way.

## <a name="6h-new-enemy"></a> Adding a New Enemy
1. Put its sprite sheet in the ‘Art/Enemies/Sprite Sheets’ folder, with all of the frames in one row.
2. In Unity, right click on the sprite sheet in the [_**Project**_](#1a-project) tab and select 'Add To Enemies Tileset'.
3. A window will open with a preview of the first frame. If it looks cut off, correct the frame width and height. If the enemy should stay in one place (like the adderlily, for example), uncheck 'Walks'.
4. Click the 'Add To Enemies Tileset' button.

This saves the first frame as its own picture, ending in ‘_0’, and adds it to the tileset. You can also do this by hand if you prefer; any picture saved in the ‘Art/Enemies’ folder with a name ending in ‘_0.png’ is added to the tileset automatically. To remove an enemy, delete both the picture and its tile in Tiled.

The first time you place it on a map, Unity creates a [_**Prefab**_](#_glossary-p-prefab) for it that simply walks around and hurts to touch, as a starting point. From there we can give it more personality with the behaviors below.

## <a name="6i-attributes"></a> Enemy Attributes
How much HP an enemy has, how hard it hits, how much experience it gives and what it drops are all stored in its own [_**data asset**_](#_glossary3-dataasset) in the ‘Resources/Data/Characters’ folder. Just select it and change the numbers in the [_**Inspector**_](#1a-inspector). Every enemy of that kind uses the same one, so changing it once changes all of them.

_Note: we used to keep these in .csv files. Those are no longer used._

## <a name="6a-mixing"></a> Mixing & Matching Behaviors

To give an enemy a behavior, select its [_**Prefab**_](#_glossary-p-prefab), and in the [_**Inspector**_](#1a-inspector) use **Add Component** to add the behavior you want, then set its fields. Add as many as make sense together. Most behaviors need the enemy to already have the basics (a Rigidbody2D and the Enemy component), which our enemy prefabs already have.

The behaviors fall into a few natural groups, covered below.

## <a name="6b-movement"></a> Movement: Patrol, Jump, LedgeStop

- **Patrol** — walks back and forth, pausing at each end. Set how long it walks and holds, and which direction it starts. (This one's been around a while; it's the backbone of most wandering enemies.)
- **EnemyJump** — makes the enemy hop on a timer. Good for frog- or spring-like creatures. The hop interval has a little built-in randomness so it doesn't look robotic. Needs a ground-check point at the enemy's feet, like the player has.
- **EnemyLedgeStop** — keeps a patrolling enemy from walking off the edge of a platform (and optionally from walking into walls). It looks just ahead of the enemy for solid ground; if there's none, it turns the enemy around. Add this to any patroller you don't want wandering off a cliff.

## <a name="6c-awareness"></a> Awareness: Sight, Chase, Flee

- **EnemySight** — gives the enemy a field of vision, drawn as a cone in the [_**Scene**_](#1a-scene) view so you can see exactly what it can see. Settings control how far it sees (**View Distance**) and how wide the cone is (**View Angle**). It only "sees" the player if they're within the cone _and_ not hidden behind a wall. Crucially, it has three **events** — **On Player Spotted**, **On Player In Sight**, and **On Player Lost** — that you can hook other behaviors to (see [Wiring Behaviors Together](#6f-events)).
- **EnemyChase** — moves the enemy toward the player. It's meant to be switched on when sight spots the player. It keeps chasing for a moment after losing sight (so the enemy looks like it's searching, not instantly giving up) and can pause a Patrol while it chases.
- **EnemyFlee** — the opposite of chase: the enemy runs _away_ from the player. Perfect for timid creatures that scatter when seen. Like chase, it's meant to be triggered by sight.

The Sight + Chase (or Sight + Flee) combination is how you make an enemy that "notices" the player and reacts. Not every enemy needs sight, though — a feral creature that just wanders and attacks anything it bumps into can skip it entirely, which reads as an animal that doesn't really care what the player is doing.

//Add Fig here showing the EnemySight vision cone drawn in the Scene view

## <a name="6d-combat"></a> Combat: Projectile, Swing, ContactDamage

- **EnemyProjectile** — fires a projectile prefab on a timer, aiming at the player if they're within range (otherwise shooting straight ahead). It's the enemy version of the player's bow, and it can even use the same Arrow prefab. Assign a projectile prefab and set the fire rate and range.
- **EnemySwing** — makes the enemy hang from a fixed point and swing back and forth like a pendulum (a spiked ball on a chain, a hanging hazard). Place the enemy at the pivot point; it swings on a rope below. Set the rope length and starting angle.
- **EnemyContactDamage** — hurts the player on contact and can knock them back. Add this to anything that should be dangerous to touch. It has a short cooldown so it doesn't drain the player instantly, and optional knockback to shove the player away.

## <a name="6j-special"></a> Special Behaviors: WallCrawler, BouncyBody, EnemyLobber & Eggs

These were made for the scuttler and the landlice, but there's no reason we can't use them on other enemies too:

- **WallCrawler** — crawls along the floor, up the walls and across the ceiling, and drops down on the hero when he passes below. Use this instead of Patrol, not together with it.
- **BouncyBody** — the hero bounces off the top of it, and gets shoved aside if he runs into it. It doesn't do any damage by itself.
- **EnemyLobber** — tosses something in an arc every few seconds, like the pregnant landlouse does with her eggs.
- **LobbedProjectile** — goes on the thing being tossed. It lands, rolls a bit and stays there.
- **HatchAfterDelay** — turns one thing into another after a while, like an egg into a landlouse. If the player destroys it first, nothing hatches.

## <a name="6e-reactions"></a> Reactions: HealthState, SpawnEnemy

- **EnemyHealthState** — watches the enemy's health and fires an event when it drops below a threshold (and another if it heals back up). Use the **On Enraged** event to make a wounded enemy faster or more aggressive — for example, speeding up its chase or shortening its attack cooldown.
- **SpawnEnemy** — when this enemy dies, it spawns smaller enemies that burst outward in an arc from where it died (think of a big creature splitting into little ones). It checks for solid ground at each spawn point and nudges the spawn upward if needed, so the little ones never end up stuck inside a wall where the player can't reach them.

## <a name="6f-events"></a> Wiring Behaviors Together with Events

The real power of this system is connecting behaviors using **events**, and you do it entirely in the [_**Inspector**_](#1a-inspector) — no code. Several behaviors (like **EnemySight** and **EnemyHealthState**) have event fields that show up as little boxes in the Inspector with a **+** button.

Here's the typical setup for an enemy that patrols until it sees the player, then chases:

1. Add **Patrol**, **EnemySight**, and **EnemyChase** to the enemy.
2. On the EnemyChase component, point its **Patrol To Pause** field at the Patrol component.
3. On the EnemySight component, find the **On Player Spotted** event, click **+**, drag the enemy itself into the object slot, and choose **EnemyChase ▸ BeginChase** from the dropdown.
4. Do the same for **On Player Lost**, choosing **EnemyChase ▸ EndChase**.

Now sight drives the chase automatically. The same pattern works for sight → flee, or for health-state → enrage (point **On Enraged** at whatever you want to change). Once you've wired one of these, the rest follow the same rhythm: pick the event, drag in the target object, choose the action.

//Add Fig here showing a UnityEvent being wired in the Inspector (On Player Spotted → BeginChase)

---

# <a name="9-time"></a> Time, Light & Saving
## <a name="9a-time"></a> How Time Passes
Time in the game doesn't pass by itself. It only moves forward when the hero travels on the overworld or sleeps. Each tile he walks takes 15 minutes, so crossing 96 tiles takes a whole day. The player can take as long as they'd like inside of a level or while standing around, and the time stays the same.

It's daytime from 6 AM to 8 PM, and night the rest of the time. Items that were picked up and enemies that were defeated come back after a day has passed. Chests, broken blocks and bosses don't.

How fast time passes can be changed with 'Minutes Per Tile' on the ‘GameManager’ [_**Prefab**_](#_glossary-p-prefab).

## <a name="9b-light-settings"></a> Light Settings
Select 'Window/Tools/Light Settings' to change:
- How the overworld looks at each hour of the day (color and brightness).
- How bright the hero's lantern is, and how much it pulses.
- How bright other lamps look during the day.

You can do this while the game is playing, and unlike most things in Unity, the changes are kept when you stop. Check 'Show that hour in game' to see a certain time of day without having to wait for it.

## <a name="9c-saving"></a> Saving the Game
The player can only save by sleeping at an inn or a campsite. The screen fades out, the night passes, and then the game asks if they want to save. There are four save files, and nothing is saved when starting a new game until the hero sleeps for the first time.

If the hero's HP runs out, the GAME OVER menu lets the player load a save or quit. If they have never saved, it says START OVER instead and goes back to the title screen.

To delete save files while testing, use 'Window/Tools/Save Files' in Unity.

---

# <a name="10-menus"></a> Menus
## <a name="10a-options"></a> Options & Colors
In the Options menu, players can choose the font, frame style and colors of the text boxes, the size of the HUD, how loud the music and sound effects are, and change the controls. _Note that there is no sound in the game yet, so the volume settings don't do anything at this point._

To change which colors the player can choose from, select 'Window/Tools/UI Colors'. The list can be edited in the [_**Inspector**_](#1a-inspector).

## <a name="10b-inventory"></a> Inventory Layout
The inventory menu is laid out in Tiled, just like a level, which means we can move things around without touching any code. Open ‘InventoryMenu.tmx’ in the ‘Maps’ folder. Each Object Layer is one page of the menu.

- Move things wherever you'd like them.
- The 'Name' of each object is what matters. For an item or a power, it's the same name used everywhere else, such as `pickled_beets` or `whip`. Pictures and text without a name are only decoration.
- When you're done, select 'File/Export', which saves it as ‘InventoryMenu.json’ in the ‘Resources/Data’ folder, where the game reads it from. Unlike a level, saving the map by itself isn't enough here.

---

# <a name="11-testing"></a> Testing
## <a name="11a-debug-menu"></a> The Debug Menu
The debug menu lets you do just about anything while playing, so you don't have to play through half of the game in order to test one thing. Press **F1** (or the **`** key) to open it. On a gamepad, hold the left stick in and press the right one. There has to be a hero in the level.

| Page | What it's for |
|---|---|
| Warp to Map | Go to any [_**Scene**_](#_glossary-s-scene). |
| Warp to X Y | Go to an exact spot. It warns you if that spot is inside of the ground, and offers the closest free one. |
| Generate Item / Enemy / NPC / Object | Puts one next to the hero. |
| Inventory | Give or take items, gear and powers. |
| Quests | Start, complete or undo any quest. |
| Hero | Heal him, change his level, attributes, coins, etc.,. Pressing confirm on 'Experience' gives him enough to level up. |
| Time and World | Change the time of day, or bring back things that were taken or defeated. |
| Cheats | Can't be hurt, never gets tired, flies through walls, etc.,. |
| Quick Save / Quick Load | A separate save just for testing. It doesn't affect the four save files. |

Cheats are turned off again whenever the game is restarted, but anything else you change (items, quests, level, etc.,) is real and will be saved if you save the game.

## <a name="11b-test-items"></a> Starting Items for Testing
Right now, every new game starts with the lantern, whip, bow, high jump, and a few of every food and medicine to make testing easier. When you want to test the game the way a player would experience it, uncheck 'Test Loadout' on the ‘GameManager’ [_**Prefab**_](#_glossary-p-prefab).

## <a name="11c-troubleshooting"></a> When Something Isn't Working
The first place to look is always the Console in Unity ('Window/General/Console'). Yellow messages are warnings, and red ones are errors. Here are some of the more common things:

| What's happening | What to check |
|---|---|
| My changes in Tiled don't show up | Did you save the map? Is 'Map/Export To Unity When Saving' checked? Then try 'Window/Tools/Bake All Maps'. |
| The color or drop options aren't in Tiled's 'Map' menu | Open ‘AdventureGame.tiled-project’ in Tiled, then restart Tiled. |
| The level is empty | The [_**Scene**_](#_glossary-s-scene) and the map need the exact same name (not including _DAY or _NIGHT). |
| An object or character doesn't show up | Look for a warning in the Console. It usually means there is no [_**Prefab**_](#_glossary-p-prefab) with the same name as the picture. |
| A portal doesn't go anywhere | Check the spelling of `Destination`. |
| There are two of the same NPC | One is in the Unity [_**Scene**_](#_glossary-s-scene) and the other is in Tiled. Delete the one in the [_**Scene**_](#_glossary-s-scene). |
| The hero falls through the floor | Those tiles need to be on the `GROUND` layer. |
| A chest is empty | Check the spelling of `Item`. It should be the 'Item Id', such as `pickled_beets`. |

## <a name="11d-tools"></a> Everything in the 'Window/Tools' Menu
All of the custom tools we've made for the project are kept in one place in Unity:

| Tool | What it's for |
|---|---|
| Dialogue Tree Editor | [Writing conversations](#3-dialogue-tree-editor) |
| Quest Editor | [Creating quests](#3i-quests) |
| Level Names | What each level is called in-game |
| Light Settings | [Time of day and lantern light](#9b-light-settings) |
| Map Colors | [Changing colors](#2j-colors) with a picture of the whole map |
| UI Colors | Which colors the player can choose in Options |
| Add Enemy To Tileset | [Adding a new enemy](#6h-new-enemy) |
| Create Tileset From Image | [Adding a new tileset](#2a-adding-a-new-tileset-in-unity) |
| Save Files | Delete save files, or open the folder they are in |
| Bake All Maps | Update every map |
| Open Baked Map Folder | Where the converted maps are kept. You shouldn't need this. |
| Build Menu Scenes | Puts back any menu [_**Scene**_](#_glossary-s-scene) that is missing |
| PlayerPrefs Editor | See or clear the saved options |
| Remove Old Stat CSVs | Deletes the old .csv files. Only needs to be used once, and then removes itself. |

---

# <a name="7-game-build"></a> Creating A Game Build
If we want to create an actual build of the game that runs as an app built for various platforms (Windows, Mac, Linux, etc.,), all we have to do is select the 'File/Build Settings...' option in the Application window of Unity, ensure that we have added the [_**Scene(s)**_](#_glossary-s-scene) we want to include in the build by checking them in the 'Scenes in Build' section (the menus and any level that a portal leads to are added automatically), and ensure the correct platform is selected in the 'Target Platform' field. Then we can select 'Build and Run' at the bottom of the 'Build Settings' window, and then choose where we'd like the exported build to be saved and voila, build created!

Before sharing a build with anyone who isn't testing the game, select the ‘GameManager’ [_**Prefab**_](#_glossary-p-prefab) in the ‘Prefabs/Utility’ folder and uncheck 'Debug Menu' and 'Test Loadout', otherwise players will be able to open the debug menu and will start the game with extra items.

# <a name="_glossary"></a> Glossary

## <a name="_glossary-a"></a> A
### <a name="_glossary-a-animation"></a> **Animation**
An animation in this sense does not refer to just the sprites themselves which compose the animation, but rather a Unity construct to which sprites can be attached. An animation can be created by right-clicking in the empty space of the right area in the [_**Project**_](#1a-project) tab and selecting ‘Create>Animation’ (towards the bottom of that menu). Essentially an animation represents a collection of sprites, along with some other metadata which determines the 'Samples' (frames per second/speed) of the animation and other various information relevant to rendering or processing the animation.

## <a name="_glossary-b"></a> B
### <a name="_glossary3-baking"></a> **Baking**
When Unity converts a map from Tiled into a smaller, faster format that the game can load. It happens by itself whenever a map is saved, but it can also be done by hand with 'Window/Tools/Bake All Maps'.

### <a name="_glossary2-behavior"></a> **Behavior (Enemy)**
A single-purpose [_**Component**_](#_glossary-c-component) that gives an enemy one piece of its personality — patrolling, jumping, seeing, chasing, fleeing, shooting, and so on. Enemies are built by combining several behaviors on one [_**Prefab**_](#_glossary-p-prefab) rather than writing one large script.

## <a name="_glossary-c"></a> C
### <a name="_glossary3-colorgroup"></a> **Color Group**
One of the four groups that colors can be sorted into: Primary, Secondary, Primary Accent and Secondary Accent. Each group can be changed without affecting the others. The hero, NPCs, enemies and maps all use the same four groups. See [Changing Colors](#2j-colors).

### <a name="_glossary-c-component"></a> **Component**
A Component is a script which gives functionality to a GameObject. Unity comes installed with many standard Components. The most basic of which is the ‘Transform’ component. Every [_**GameObject**_](#_glossary-g-gameobject) automatically has a Transform component when they are created, which indicates its physical location in the game world (an X/Y/Z coordinate used to position the [_**GameObject**_](#_glossary-g-gameobject) in the game world). There are many other standard Components such as the SpriteRenderer, which renders a 2D image which most of our art assets will probably have. Any custom written scripts are also considered Components. You can learn more about individual Components and what they do in the Unity 2022.3 LTS Manual here [https://docs.unity3d.com/2022.3/Documentation/Manual/](https://docs.unity3d.com/2022.3/Documentation/Manual/)

### <a name="_glossary3-console"></a> **Console**
The tab in Unity where messages, warnings (yellow) and errors (red) are shown. If something isn't working the way it should, this is the first place to look.

### <a name="_glossary3-customproperty"></a> **Custom Property**
Extra information we can add to a map, layer, tile or object in Tiled by clicking the '+' icon at the bottom of the Properties window. It has a name, a type (text is called ‘string’, whole numbers ‘int’, decimal numbers ‘float’, and on/off is ‘bool’) and a value. This is how we tell a portal where to go or a chest what's inside, for example.

## <a name="_glossary-d"></a> D
### <a name="_glossary3-dataasset"></a> **Data Asset**
A file in Unity that only holds information, such as how much HP an enemy has or what an item does. (The Unity term for this is ‘ScriptableObject’.) Select one and change its values in the [_**Inspector**_](#1a-inspector). Everything that uses it is updated at once, which is what makes them so useful.

### <a name="_glossary3-debugmenu"></a> **Debug Menu**
A menu that is only for testing, opened with F1. It can take the hero anywhere, give him anything and change just about everything. See [The Debug Menu](#11a-debug-menu).

### <a name="_glossary3-drop"></a> **Drop**
Something an enemy leaves behind when it's defeated. See [What Enemies Drop](#8b-drops).

## <a name="_glossary-e"></a> E
### <a name="_glossary3-endurance"></a> **Endurance**
How much traveling the hero can do before he needs to rest. It goes down as he walks on the overworld, and is also the limit for his [_**Stamina**_](#_glossary3-stamina).

### <a name="_glossary2-event"></a> **Event (UnityEvent)**
A connection point in the Inspector that lets one component trigger an action on another without any code. Behaviors like EnemySight expose events (e.g. "On Player Spotted") that you can wire to actions (e.g. "BeginChase") by dragging in a target object and picking the action from a dropdown.

### <a name="_glossary3-exp"></a> **EXP**
Short for "experience points". The hero gets these from defeating enemies, and gains a level once he has enough.

## <a name="_glossary-g"></a> G
### <a name="_glossary-g-gameobject"></a> **GameObject**
Unity defines a GameObject as a “Base class for all entities in Unity Scenes.” Essentially, everything that can be placed into the Game World is a GameObject. Including sprites, tile maps, the camera, and UI elements.

## <a name="_glossary-h"></a> H
### <a name="_glossary3-hud"></a> **HUD**
Short for "heads-up display". The bars and numbers shown on the screen during the game, such as HP, endurance and coins.

## <a name="_glossary-l"></a> L
### <a name="_glossary3-layer"></a> **Layer (Tiled)**
A map in Tiled is made of several layers stacked on top of each other. Tile Layers hold tiles, and Object Layers hold objects such as chests, NPCs and enemies. Some layer names have a special meaning, see [Layer Names That Do Something](#2e-layer-names).

## <a name="_glossary-n"></a> N
### <a name="_glossary2-node"></a> **Node**
In the Dialogue Tree Editor, a Node is a single box in the conversation flowchart. A **Dialogue Node** is one line a character speaks; a **Dialogue Option** is one choice the player can make. Nodes are connected by lines to form the branching flow of a conversation.

### <a name="_glossary2-npc"></a> **NPC**
Short for "non-player character" — any character in the world the player doesn't control, such as a villager, shopkeeper, or quest-giver. In our project an NPC is a [_**GameObject**_](#_glossary-g-gameobject) with an **NPC** [_**Component**_](#_glossary-c-component) (holding its name and portrait) and usually an **NPCDialogue** component (holding its conversation). An NPC can also be flagged hostile, making it behave like an enemy. NPCs can be placed directly in Tiled, see [Placing an NPC in Tiled](#7a-placing).

## <a name="_glossary-p"></a> P
### <a name="_glossary3-power"></a> **Power**
A permanent ability or piece of gear the hero can find, such as High Jump, Destruct or the Whip. See [Gear & Powers](#5e-gear).

### <a name="_glossary-p-prefab"></a> **Prefab**
A Prefab is an extension of a [_**GameObject**_](#_glossary-g-gameobject) that has been saved as a predefined, specific instance of that GameObject. In our project, almost everything will have a Prefab, besides tiles. Essentially anything that interacts with the player or the world. The Player, NPCs, Enemies, Items, etc., will all have a corresponding Prefab that has all the of the appropriate functionality for the [_**GameObject**_](#_glossary-g-gameobject) saved so that it can be loaded into the world in a specific way.

## <a name="_glossary-q"></a> Q
### <a name="_glossary2-questdb"></a> **Quest Database**
A single asset that holds the list of all quests in the game — their IDs, names, and descriptions. When it exists, the Dialogue Tree Editor can show quest choices as a convenient dropdown instead of asking you to type quest IDs by hand. Created via **Create ▸ Dialogue Editor ▸ Quest Database** (or the shortcut button in the editor's Quest Events section). The easiest way to edit it is with the [Quest Editor](#3i-quests).

## <a name="_glossary-s"></a> S
### <a name="_glossary-s-scene"></a> **Scene**
A Scene is essentially the equivalent of a level. Each Scene is loaded from the project separately. Scenes should be named the same name as the Tiled map upon which they are based. For example if the name of the Tiled map is “Dungeon1.json“, the Scene should be named “Dungeon1“. If a level has a day and a night map (‘Dungeon1_DAY‘ and ‘Dungeon1_NIGHT‘), the Scene is still just named “Dungeon1“. The reason being that the MapManager script uses the Scene name to load the appropriate map from the ‘...Assets/Resources/Maps’ folder.

### <a name="_glossary3-spritesheet"></a> **Sprite Sheet**
A single ‘.png’ file with all of the frames of an animation in it. For NPCs and enemies, all of the frames should be in one row and be the same size.

### <a name="_glossary3-stamina"></a> **Stamina**
Used up by attacking, jumping, etc., and refills quickly. Not to be confused with [_**Endurance**_](#_glossary3-endurance), which is the most stamina the hero can have.

## <a name="_glossary-t"></a> T
### <a name="_glossary2-terrainmod"></a> **Terrain Modifier**
A small settings asset that describes how a piece of terrain affects the player — speed, friction, jump height, gravity, and hazards. The same kind of asset is used for both surface terrain (ice, sand) applied via a **TerrainType** component, and volume terrain (water, quicksand) applied via a **TerrainVolume** component. Created via **Create ▸ Game ▸ Terrain Modifiers**.

### <a name="_glossary-t-tileset"></a> **Tileset**
A collection of tiles contained in a single ‘.png’ file. Tilesets are split when importing into Tiled / Unity respectively. Standard tile size for our project is 16 x 16 pixels. No spacing between tiles in the art file. “Blank” or “empty” tiles (a completely transparent area devoid of any pixels in a single tile area) in the Tileset are also considered tiles and will be assigned a number ID/index of their own upon splitting the Tileset. In Tiled, a Tileset is saved as a ‘.tsx’ file that can be shared by several maps. A Tileset can also be a ‘Collection of Images’, where each tile is its own picture, which is what we use for objects, items and enemies.

## <a name="_glossary-w"></a> W
### <a name="_glossary3-world"></a> **World (Tiled)**
Several maps placed next to each other in Tiled to form one large area, such as the overworld. See [Worlds](#2n-worlds).

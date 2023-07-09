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

## Creating & Editing Maps
## Creating A Game Build
## Glossary

# <a name="1-getting-started"></a> Getting Started
## <a name="1a-working-in-unity"></a> Working in Unity
### <a name="1a-navigating-the-interface"></a> Navigating the Interface
First we will begin by familiarizing ourselves with Unity’s interface. Below is a screenshot of a standard ‘TEST‘ Scene, along with some labeled elements.

These are the most basic and important elements of navigating the interface. Almost everything takes places in one of these windows/tabs.

### <a name="1a-scene"></a> Scene
Scene view is where we can move and manipulate GameObject(s) in the physical space of the ‘Game World’. Almost everything in Unity is considered a GameObject. If it’s in the game, chances are it is derived from a GameObject. They are essentially the building blocks of making games in Unity. A Prefab is very similar, except that it has been predefined by the user to always behave in a specific way or perform a specific function. GameObject(s) and Prefab(s) can be dragged and dropped from the Project tab directly into the Scene view/Game World.

### <a name="1a-hierarchy"></a> Hierarchy
A list of all the GameObject(s) the current Scene is displayed here in a list format. This is almost the same as the Scene view in the sense that GameObject(s) can be placed here directly from the Project tab, yet it can be easier to find and select specific GameObject(s) here due to the list format, particularly if you know the name of the GameObject in a scene where there may be hundreds or even thousands of GameObject(s).

### <a name="1a-project"></a> Project
This is where we navigate to the physical location of the files used in the project and add new art and other assets to the project. Notice that this is displayed in both in List format, on the left portion of the tab (for folder navigation only, not for selecting or adding new files), and Icon format in the right portion of the tab (for dragging and dropping assets, examining details of selected assets, etc.,). 
Assets such as art and music or sound effect files can be added to the project by dragging/dropping from a file navigation application such as Windows Explorer or Finder (if using Mac OS) into the Project tab. Add new assets (GameObject(s), Prefab(s), etc.,) to the current Scene by dragging from this right area and moving them to either the Hierarchy tab, or to the Scene view tab directly.

### <a name="1a-game"></a> Game
Game View is where we can see a preview of the game, approximately as the player should see it. Some things (such as UI elements, because they are based on screen position and may be too large to fit within this window) may look strange here, and resolution can be a bit distorted based on how big the window and the application itself are in your OS. In other words, this view likely won’t be pixel perfect, and may even play worse in terms of performance and quality than if you were to create an actual build, which we will go over later but it is sufficient for most testing purposes. Game view can also be set to ‘Maximize on Play‘ with the click of a button just under the Game tab to the right indicated in Fig 1.2 below, though even when maximized resolution will still be distorted based on window size. 


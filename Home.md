Welcome to the ebuddi wiki!

In this document you will find essential info helping you to pick up the project and collaborate.

At this moment best version of Unity to use if 5.2.3p3 due to video plugin incompatibility. Changing that is already on the [todo list](https://trello.com/b/I9UdACr9/todo)

# Unity scenes
All Unity scenes can be found in Assets/scenes
## Splash
Initial scene containing disclaimer and loading up the Title scene
## Title
User is asked for the language (at the moment only Liberian English is supported), and registration details.
User data is saved locally in the folder in Application.persistenDataPath
http://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html
After registration user is introduced to the modules by virtual "buddy"

## Scene1 - Donning
Donning scene is accessible through tap on the first poster in Title scene
(add preview of the poster)
In Donning scene user is asked to choose the protection level Basic or Enhanced.
User is taken to the equipment stand and picking the correct equipment from the shelves.
User is guided through the process of putting on the equipment in the right order and keeping all safety critical steps in mind.
After completing the guided donning section user will have to perform the donning process twice without making any mistakes.

###Code overview
(code overview of the important classes and manager specific for this module will be here)

## Scene2
## Scene3
## Scene4


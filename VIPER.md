# VIPER ARCHITECTURE
### What is VIPER? 
* Is an acronym for View, Interactor, Presenter, Entity and Router.
* Is Based on Single Responsibility Principles which guides towards a cleaner architecture, to have a better iOS project structure.

### For what type of projects is it oriented?
* it's best used in large projects of high complexity.

### V.I.P.E.R
* **View:** Send the user's actions to the presenter and to teach what the presenter tells it.
* **Interactor:** The interactor is responsible for pulling data from the model layer, and its implementation is completely independent of the user interface.
* **Presenter:** Its responsibility is to take data from the interactor into user actions.
* **Entity:** Contains the basic model of objects used by the interactor.
* **Router:** It has all the navigational logic to describe what the display wants to show and when it wants to show it.

### Advantages of VIPER
* Simplifies complex projects.
* Makes it scalable.
* Undock the code to re-use and test it again.
* Divides the application components according to their role.
* Facilitates automatic test writing.
* Makes source code clearer, more compact and reusable.
* Easy to add new features.
* Makes the codebase looks similar.

### How it Works

https://camo.githubusercontent.com/c33c095fbfcdfa752d33fe15ece4b9fc503ef5334888f26418faf1a743fcc896/68747470733a2f2f692e696d6775722e636f6d2f515539696a70432e706e67



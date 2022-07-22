# Clean Architecture
[The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) is the system architecture guideline proposed by Robert C. Martin (Uncle Bob) derived from many architectural guidelines like:

* [Hexagonal Architecture](http://alistair.cockburn.us/Hexagonal+architecture) (a.k.a. Ports and Adapters) by Alistair Cockburn and adopted by Steve Freeman, and Nat Pryce in their wonderful book [Growing Object Oriented Software](http://www.amazon.com/Growing-Object-Oriented-Software-Guided-Tests/dp/0321503627)
* [Onion Architecture](http://jeffreypalermo.com/blog/the-onion-architecture-part-1/) by Jeffrey Palermo
* [Screaming Architecture](http://blog.cleancoders.com/2011-09-30-Screaming-Architecture) from a blog of mine last year
* [DCI](http://www.amazon.com/Lean-Architecture-Agile-Software-Development/dp/0470684208/) from James Coplien, and Trygve Reenskaug.
* [BCE](http://www.amazon.com/Object-Oriented-Software-Engineering-Approach/dp/0201544350) by Ivar Jacobson from his book Object Oriented Software Engineering: A Use-Case Driven Approach

This architecture is one of the guidelines adhered to by software engineers to build scalable, testable, and maintainable software.

## The Clean Architecture
Here’s the clean architecture illustration created by Robert Martin:

![image](https://user-images.githubusercontent.com/65177175/180463329-6c99238a-1399-4928-8b92-d6605bf308db.png)

We can see there are four layers in the diagram. Blue layer, Green layer, Red layer, and Yellow layer.

Each circle represents different areas of the software. The outermost layer is the lowest level of the software and as we move in deeper, the level will be higher. In general, as we move in deeper, the layer is less prone to change.

## Clean Architecture in Android
Clean architecture is also referred to as Onion architecture as it has different layers. As per our requirement, we need to define the layers, however, architecture doesn’t specify the number of layers.

For a basic idea, let us consider there are three layers for now

![image](https://user-images.githubusercontent.com/65177175/180465683-d11743c3-29eb-4b2e-8b32-c1d807af264e.png)

* Presentation or APP: A layer that interacts with the UI, mainly Android Stuff like Activities, Fragments, ViewModel, etc. It would include both domain and data layers.
* Domain: Contains the business logic of the application. It is the individual and innermost module. It’s a complete java module.
* Data: It includes the domain layer. It would implement the interface exposed by domain layer and dispenses data to app

In an Android App, we need to have different modules to make things work out of the box. Let’s have a look at how the clean architecture applies to Android with the different section as below

![image](https://user-images.githubusercontent.com/65177175/180464197-d1bd6804-6898-472b-894f-200a39afa6d2.png)

To implement the clean architecture in Android we need to first understand a few things.

* UseCases
* Repositories
* Mappers

### UseCases
These are also known as interactors. Each individual functionality or business logic unit can be called a use case. Like fetching data from a network or reading data from database, preferences, etc can be referred to as use cases. Usecases are the business logic executors that fetch data from data source either remote or local and gives it back to the requester in our case it would be the app layer.

### Repository
The repository is an interface that we create in our domain module. And Repository Implementation will be in the data module. Here use cases acts as a mediator between our Repository interface and app module.

### Mappers
Mappers by the name itself are suggesting that it maps from one type to another type. Actually, in our apps, we use the same object which we receive from the server to set details to UI.
However, it would be a good practice to map the server model to the app model, where the app model contains only the data required to be consumed nothing else. Do not get confused POJO(Plain Old Java Object) or Data Model or Object class or Entity refers to the same term.

## Data Flow
Let’s get started with Data flow. If a user event is triggered in UI then we communicate it with ViewModel or presenter to take necessary action. Then ViewModel connects with the use case to get the result for the action.

The use case then interacts with the repository class to get the solution from appropriate data sources like network or database or preference. Following is the image of data flow we discussed

![image](https://user-images.githubusercontent.com/65177175/180464700-e04f5233-65be-43de-8f3d-476543e64aac.png)

It is important to mention that this flow can only go from an **outer circle to an inner circle**, check the first layers diagram to better understanding.

To see an example check this [repo](https://github.com/logang-bot/cleanArchKotlin)


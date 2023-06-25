## Notice
> Somewhat outdated, but not too different from what I have right now (26th June 2023)
---

Here, I will explain the app's architecture. It is kind of a frankenstein of Clean Architecture and simplified DDD and with a whole shaker of my preferences. It's divided into three main folders:
1. `core` - for all components that can be shared, or things that just doesn't really fit the other two.
2. `features` - pretty self-explanatory, for example `auth`, `accounts`, `transactions`, `budgets`, etc.
3. `presentation` - also very self-explanatory, all UI related matters will be here.
---
# `core` folder
To make it short, things that will be shared throughout the app, and don't particularly fit into a specific `feature`.

## `errors`
Any and all app exceptions and failures will be kept here. There is an `exceptions.dart` and `failures.dart` which keeps the `base` classes for them respectively. Then, there are folders for feature-specific errors, such as `auth_errors`, `network_info_errors`, etc.

## `infrastructure`
My intent is for third-party services, initialization, etc. to be here. Each party is divided into it's own folders. For example, `drift` and `supabase`. To further explain, let's look at `drift`'s setup. 

`drift` is a unique case in that it will be instrumental in the entire app, so inevitably I will have some of its code in the `feature` folder. `drift`'s database setup, tables and `drift`-generated data classes will be kept here. That means most of the work regarding local will be in this folder, but to access the database, we will extensively use DAO's. These DAO's will be in the data layer inside each feature. 

## `network_info`
This will keep all the logic for providing connection information to the app.
> I'm contemplating whether to put this in infrastructure as well.

## `util`
This is for very specific utility code. As of now, there's only `logger.dart` and `printer.dart`. I'm expecting for things like extensions, helper code and really just things that don't particularly fit in other folders.

---
# `features` folder
Despite the `core` folder meaning the "centre" of the app, realistically everything in the app is centered around its features. Anyhow, this folder is pretty self-explanatory. But it may be a little confusing on what *actually* encapsulates a "feature". And to that, I say figure it out yourself. For now, it's along the lines of `auth`, `accounts`, `transactions`, `budgets`, and more.

Now let's go into a hypothethical `feature` folder.

## `data`
This is the bottom-most layer. It communicates with the dirty outer-world and catches errors right then and there. It then propagates a `Failure` to the upper layers for them to handle.

## `domain`
This holds the app-specific business logic. It holds the `entities` and `repository`. Usually a feature would have only one repository, but it wouldn't be impossible to have multiple repos. It exposes an API which the `presentation` controllers can take ahold of and do whatever they want.

## (in consideration) `interactors`
This is basically the same thing as `usecases`. These will be providers which communicate with the repo and the UI. To put it simply, it delegates the handling of communication with the `domain` from the UI controllers to itself. And the UI simply watches its state.  

---
# `presentation` folder
This is where the majority of the Flutter specific code will live in. It's where the UI will be kept.

## `debug`
This is honestly just a bundle of screens for me test out features and implementing them. I do not expect much organization here aside from a folder of the debug-feature screen and its controllers.

## `router`
This will contain all the navigational setup and code.

## `screens`
This is the hero of the folder. The app's screens and controllers will all be kept in here.

## `themes`
Not much explaining needs to be done here no? It's all the theme data.

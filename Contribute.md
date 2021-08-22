Flamingo has a lot of features that makes it fun and easy to build telegram bots in c#, but this features are extremely extendable! ( using provided basics ); `Filters` for example, base class for filters is implemented that helps creating custom filters quickly! but flamingo may have more useful filters ready to use ( for each type of update ), so the devs don’t have to make them by their own.

## Where exactly?
Here is a list of things that can be extended to provide a quicker setup for devs:

### Filters
Help flamingo to carry much more filters ready to use!

base classes are under:
```cs
namespace Flamingo.Filters
```

Filter for each update type is under a separated directory. `Flamingo/Filters/MessageFilters` for message updates as an example.

see [MessageFilters](https://github.com/immmdreza/FlamingoFramework/tree/Flamingo-Adult/Flamingo/Filters/MessageFilters) for an example of _"how to create custom filters."_

### Filter attributes
filters as attributes are extremely needed because of their usage in Avd handlers.

They’re under:
```cs
namespace Flamingo.Attributes.Filters
```

Just like normal filters, filter attributes are under a separated directory for each update type. `Flamingo/Attributes/Filters/Messages/` for message updates.

see [Filter Attributes For Messages](https://github.com/immmdreza/FlamingoFramework/tree/Flamingo-Adult/Flamingo/Attributes/Filters/Messages) as an example of creating filter attributes.

### Await able handlers
You can create custom await-able handlers just like [AwaitInComingText](https://github.com/immmdreza/FlamingoFramework/blob/Flamingo-Adult/Flamingo/Fishes/Awaitables/AwaitInComingText.cs)

### Extension methods for condiments
User friendly methods are a lovely part of this project! methods like `ReplyText()` `EditText()` and more …

these are extension methods for `ICondiment<T>`

see examples at [here](https://github.com/immmdreza/FlamingoFramework/tree/Flamingo-Adult/Flamingo/Condiments/Extensions)
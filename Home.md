# Welcome to the **SimpleAI** project.

SimpleAI is a small and (hopefully) easy to use C++ library for behaviour tree based AI. It's main focus is about games - but of course it can be used for other things, too. The project is released under the MIT license and thus can be used for open source as well as commercial and closed source projects. If you use it, it would be nice to provide a link to the github page.

## Features:

* Header only c++11
* Threadsafe (hopefully, checked with hellgrind, tsan and other tools)
* LUA and XML script interface to create the trees - but every other data source
  is possible, too. The LUA and XML script interfaces are just implemented as an
  [example](https://github.com/mgerhardy/simpleai/blob/master/src/run/behaviours.lua)
  even though they are of course fully usable to create behaviour trees.
* Aggro list implementation
* Several standard selectors and conditions (see below)
* Group management
* Movement implementations for steering
* Network based remote debugging with live editing of the behaviour tree
* QT5 based remote debugger
 * can also be used for other AI implementations. (E.g. there are java protocol classes)
 * [example](https://github.com/mgerhardy/simpleai/blob/master/contrib/exampledebugger) on how to extend the debugger to render application specific stuff into the map view.
* [[Zone]] support (each zone can be debugged separately)
* [[Filter]] support

![](https://raw.githubusercontent.com/wiki/mgerhardy/simpleai/images/aidebugger.png)
## Compile the lib:

### autotools based compilation
* `./autogen.sh`
* `./configure`
* `make`
* `make install`

### cmake based compilation
* `cmake CMakeLists.txt`
* `make`

## Compile the remote debugger

* `cd src/debug`
* `qmake`
* `make`

### cmake based compilation
* `cmake CMakeLists.txt -DSIMPLEAI_DEBUGGER=ON`
* `make`

## Running it:

SimpleAI comes with a small tool that is located in src/run. You can
execute your own trees with:

  `./simpleai-run -file src/run/behaviours.lua`

After you ran it, you can connect with the remote debugger and inspect the live
state of every spawned `AI` entity.

## Using it:

* Make sure your game character extends `ICharacter` or includes it as component.
* Implement your behaviour tree loader by extending the class `ITreeloader`.
* Extend the `AIDebugger` to deliver your own `MapView` that renders the map of
  your game.
* Add your own condition, filter and task factories to the `AIRegistry`.
* Assign attributes to your game characters that should be shown in the
  debuggers live view.

As the name states, it should be easy to use and to integrate into your game. You have the ability to create new customized actions, override existing ones with your own implementations and so on.

To integrate the AI into your game, your game entity class should implement or include the `ai::ICharacter` interface. You only have to call the `ICharacter::update` method to get the AI and the character updated. You can view the included `simpleai-run` tool for getting an idea on how to do this.

Once this step is done, you can go on with creating new actions for your game. All you have to do for this is to extend `ai::ITask`. The entity instance given the `doAction` method contains the `ai::ICharacter` that you bound to your game entity.

After implementing these actions, all you have to do in order to use them with e.g. the existing `LUATreeLoader` is to add them to the registry. Just call `registerNodeFactory` on your `ai::AIRegistry` instance and you are ready to write LUA scripts with it. Again, as a reference, just check out the example code.

See this as an example:

```C++
#pragma once

#include <AI.h>
#include <tree/ITask.h>

namespace ai {
namespace example {

class ExampleTask: public ITask {
public:
	TASK_CLASS(ExampleTask)
	NODE_FACTORY(ExampleTask)

	TreeNodeStatus doAction(AI& /*entity*/, long /*deltaMillis*/) override {
		//ICharacter& chr = entity.getCharacter();
		return FINISHED;
	}
};

}
}
```

Note the usage of a few macros that makes your life easier:
* TASK_CLASS
* NODE_FACTORY
* CONDITION_CLASS
* CONDITION_FACTORY

Now you only have to do:

```C++
ai::AIRegistry registry;
registry.registerNodeFactory("ExampleTask", ai::example::ExampleTask::FACTORY);

ai::LUATreeLoader loader(registry);
loader.init(allMyLuaBehaviourTreesInThisString);
const ai::TreeNodePtr& root = loader.load("BehaviourNameEgDefensiveBehaviour");
```
The root node created by the load method should be given to your `ICharacter` implementation which holds an instance of the `AI` class. Each SimpleAI controlled entity in your world will have one of them.

As a default set of conditions, nodes and filters that SimpleAI already comes with:
* Conditions
    * And
    * False
    * Not
    * Or
    * True
    * Filter
    * HasEnemies
    * IsGroupLeader
    * IsInGroup
    * IsCloseToGroup
* Nodes
    * Invert
    * Parallel
    * PrioritySelector
    * ProbabilitySelector
    * RandomSelector
    * Sequence
    * Print
    * Steer
    * Idle
* Filter
    * SelectEmpty - clears the selection
    * SelectHighestAggro - put the highest aggro CharacterId into the selection
    * SelectGroupMembers - select all the group members of a specified group
    * Last - only put the last entry of a filter to the list
    * First - only put the first entry of a filter to the list
    * Random - only preserve n random entries of the sub filters
    * Union - merges several other filter results
    * Intersection - intersection between several filter results
* Steering
    * TargetSeek
    * TargetFlee
    * GroupSeek
    * GroupFlee
    * FollowGroupLeader
    * Wander

## What about the remote debugging?

The remote debugger can also render your custom map widget which allows you to show the characters in their "natural" environment instead of on a white plane. You can choose which entities should be available for remote debugging. The included `Server` class handles the serialization of the entities. You can create one instance of a server per game map you have. Once you add an entity to the server, it gets automatically serialized and is broadcasted to all connected clients. If no client is connected, nothing is serialized and thus the remote debugging has almost no performance influence.

The remote debugging can only be active for one `Zone`. So every other zone is also not affected by the debugging overhead. Usually you would split a zone by logical units, like one map is one zone. But you can also split them up into logical units like boss ai, supporter ai, ... and so on.

Features so far:
* Render the behaviour tree
* Show the aggro state
* Show the attributes that are assigned to an entity
* Pause execution of a zone
* Single step in a zone (after it was paused)
* Reset states of the AI in a zone
* Live editing of the behaviour tree (update, add, remove)

Examples on how to customize the debugger
* [some classes](https://github.com/mgerhardy/simpleai/blob/master/contrib/exampledebugger) that provide a custom map view and map item rendering with custom data from attributes.

Small example use case:
* https://github.com/mgerhardy/engine/tree/master/src/modules/backend/entity/ai
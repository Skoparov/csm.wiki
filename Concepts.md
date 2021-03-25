## Concepts
* [Stateful object](https://github.com/Skoparov/csm/wiki/Concepts/#stateful-object)
* [State](https://github.com/Skoparov/csm/wiki/Concepts/#state)
* [Event](https://github.com/Skoparov/csm/wiki/Concepts/#event)
* [Guard](https://github.com/Skoparov/csm/wiki/Concepts/#guard)
* [Action](https://github.com/Skoparov/csm/wiki/Concepts/#action)
* [Transition table](https://github.com/Skoparov/csm/wiki/Concepts/#transition-table)
* [Action Rules](https://github.com/Skoparov/csm/wiki/Concepts/#action-rules)
* [Predicate wrappers and convenience typedefs](https://github.com/Skoparov/csm/wiki/Concepts/#predicate-wrappers-and-convenience-typedefs)

### Stateful Object
A stateful object is your object that you need a state machine for. In addition to the data related to the object itself it must also contain the declaration of the transition table, the states and might contain the declaration of the action rules, actions and guards. The object must inherit from the `csm::StatefulObject` base class which provides definitions for various types used to declare states, transition tables and event rules.

### State
`csm` operates with two types of states. The first one is the external states, which mush be declared as an enum. The second type is internal states, which mush inherit the `State` base class defined in `csm::StatefulObject` and specialized with the corresponding enum. This separarion exists to decouple the states operated by the state machine from the external states that might be used by external entities and allow the user to make internal states private.

Internal states might define entry\exit actions that are called upon the corresponding transition. These definitions are optional. Both of the actions are supplied with the state information, a reference to the object itself and a reference to the action that caused the transition. The definition of a state might look like this:
```c++
enum class ObjectState{ _1 };

struct Object : csm::StatefulObject<Object>
{
  struct State1 : State<ObjectState::_1>
  {
    template<SwitchState To, class Event>
    void OnEnter(Object&, const Event&){}

    template<SwitchState To, class Event>
    void OnLeave(Object&, const Event&){}
  };
};
```
### Event
An event is simply any structure or a class that might or might not contain any information. It is used to alter the data of a stateful object or it's state.
### Guard
A guard or a trait is a functional object that is used to define the transition or action rules. It must define a function call operator that accepts a reference to the corresponding stateful object as it's only argument and returns `bool`. The definition of a guard might look like this:
```c++
struct Object : csm::StatefulObject<Object>
{
  struct Guard{ bool operator()(Object&){ return ...; } };
};
```
### Action
An action is a functional object that is used to change the data of the corresponding stateful object. It must define a function call operator that accepts a reference to the corresponding stateful object and the event that triggered it. It also must return `void`. The definition of an action might look like this:
```c++
struct Object : csm::StatefulObject<Object>
{
  struct Action{
    template<class Event>
    bool operator()(Object&, const Event&){ /* do some stuff */ }
  };
};
```
### Transition table
A transition table defines the rules of state transitions. It must be declared in any stateful object class. A transition table can contain one or more entries, with each of them representing a set of conditions leading to some single state. A general structure of a single entry is:
```
(From<State1, ...> && On<Event1, ...> && If<Predicate1, ...>) ||
(From<State2, ...> && On<Event2, ...>) || 
...
= To<TargetState>
```
The `From<> && On<> && If<>` represents a single statement of an entry, while such statements can be combined using the `||` operator. `From` contains the source states of a single statement, `On` determines the events that can trigger the transition for this statement, and `If` is an optional construction that determines the conditions for the statement. If the `If` is ommited, the transition will occur unconditionally upon meeting the requirement of `From` and `On`.

The statements and entries are processed from top to bottom until the first statement which conditions are satisfied is found. If there are other statements that can also yield a posititive result, they will be ignored.

An example of a stateful object with a defined transition table is as follows:
```c++
enum class ObjectState{ _1, _2, _3 };
struct Event1{};
struct Event2{};
struct Event3{};

struct Object : csm::StatefulObject<Object>
{
  struct State1 : State<ObjectState::_1>{};
  struct State2 : State<ObjectState::_2>{};
  struct State3 : State<ObjectState::_3>{};  
  struct Guard1{ bool operator()(Object&){ return ...; } };
  struct Guard2{ bool operator()(Object&){ return ...; } };
  
  static constexpr auto Table{ csm::MakeTransitions(
        (From<State1> && On<Event1>) ||
        (From<State2> && On <Event1> && IfAnd<Guard1, Guard2>)
          = To<State3>,
        From<State1, State3> && On<Event2, Event3> = To<State2>
  )};
};
```
## Action Rules
Actions rules define the actions that events should trigger and conditions for these actions. The definition is optional and can be omitted. The syntax of the rules is very similar to that of the transition table:
```
(On<Event1, ...> && If<Predicate1, ...>) ||
(On<Event2, ...> && If<Predicate2, ...>) || 
...
= Do<Action1, ...>
```
Just as with the transition table, the rules are comprised of one or more entries, which are in turn can contain one or more statements. The `If` is also optional, ommiting it would result in unconditional application of the corresponding event. The difference is that the `Do` can contain several actions.

An example of a stateful object with defined action rules is as follows:
```c++
enum class ObjectState{ _1, _2, _3 };
struct Event1{};
struct Event2{};
struct Event3{};
struct Event4{};

struct Object : csm::StatefulObject<Object>
{
  struct State1 : State<ObjectState::_1>{};
  struct State2 : State<ObjectState::_2>{};
  struct State3 : State<ObjectState::_3>{};  
  struct Guard{ bool operator()(Object&){ return ...; } };
  
  struct Action1{
    template<class Event>
    bool operator()(Object&, const Event&){ /* do some stuff */ }
  };
  
  struct Action2{
    template<class Event>
    bool operator()(Object&, const Event&){ /* do some stuff */ }
  };
  
  // table is obligatory
  static constexpr auto Table{ csm::MakeTransitions(
        (From<State1> && On<Event1>) = To<State2> 
  )};
    
  static constexpr auto ActionRules{ csm::MakeActionRules(
        On<Event1> ||
        On<Event2> && If<Guard> = Do<Action1>
        On<Event3, Event4> = Do<Action1, Action2>
  )};
};
```
## Predicate wrappers and convenience typedefs

Both transition tables and action rules share the same `If` statement. The barebone `If` checks that all of the provided guards return `true`, which is not always what is required, so `csm` provides several convenience predicate wrappers and typedefs that are defined in `csm::StatefulObject`.

### Predicate wrappers
* `Not<P>` negates the result of the underlying predicate
* `All<P1, ...>` checks that all of the provided predicates yield `true`
* `Any<P1, ...>` checks that one or more provided predicate yields `true`
* `None<P1, ...>` checks that none of the provided predicates yield `true`

### Convenience typedefs
* `IfNot<P>` equvivalent to `If<Not<P>>`
* `IfAny<P1, ...>` equvivalent to `If<Any<P1, ...>>`
* `IfNone<P1, ...>` equvivalent to `If<None<P1, ...>>`

All of the wrappers support nesting, which allows for constructions like `Any<Not<...>, All<...>>` etc.
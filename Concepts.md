## Concepts
* [Syntax definitions](https://github.com/Skoparov/csm/wiki/Concepts/#syntax-definitions)
* [State](https://github.com/Skoparov/csm/wiki/Concepts/#state)
* [Event](https://github.com/Skoparov/csm/wiki/Concepts/#event)
* [Guard](https://github.com/Skoparov/csm/wiki/Concepts/#guard)
* [Action](https://github.com/Skoparov/csm/wiki/Concepts/#action)
* [Transition table](https://github.com/Skoparov/csm/wiki/Concepts/#transition-table)
* [Action Rules](https://github.com/Skoparov/csm/wiki/Concepts/#action-rules)
* [Predicate wrappers and convenience typedefs](https://github.com/Skoparov/csm/wiki/Concepts/#predicate-wrappers-and-convenience-typedefs)

### Syntax definitions
All the syntax constructions required to declare transition tables and action rules are provided by `csm::SyntaxDefinitions` base class. It only contains type definitions and constexpr empty struct members.

The `csm::SyntaxDefinitions` class is separated from the `csm::StateMachine` class to allow the creation of base classes defining common logic for several derived classes, as `csm::StateMachine` needs a derived class as it's template argument. 

If you inherit from `csm::StateMachine` and the class already has `csm::SyntaxDefinitions` as it's base class, the 'csm::tags::NoSyntaxDefinitions' tag should be passed to `csm::StateMachine` as it also inherits `csm::SyntaxDefinitions` by default.

Example:
```c++
enum class ObjectState{ _1 };

struct BaseObject : csm::SyntaxDefinitions<ObjectState>
{
  /* some logic */
};

struct Object : BaseObject, csm::StateMachine<Object, ObjectState, tags::NoSyntaxDefinitions>
{
  /* some logic */
};

```
### State
The library operates with two types of states. The first one is the external state, which must be declared as an enum. The second type is internal in relation to the user defined stateful object, must inherit the `State` base class defined in `csm::SyntaxDefinitions` and specialized with the corresponding enum value. This separarion exists to decouple the states operated by the state machine from the external states that might be used by external entities, which allows the user to make internal states private.

Internal states might define entry/exit actions that are called upon the corresponding transition. These definitions are optional. Both of the actions are supplied with the state information, a reference to the object itself and a reference to the action that caused the transition.

Example:
```c++
enum class ObjectState{ _1 };

struct Object : csm::StateMachine<Object, ObjectState>
{
  struct State1 : State<ObjectState::_1>
  {
    template<SwitchState From, class Event>
    void OnEnter(Object&, const Event&){}

    template<SwitchState To, class Event>
    void OnLeave(Object&, const Event&){}
  };
};

```
Upon a transition from `State1` to `State2` caused by `Event`, the state machine does the following:
* Call `OnLeave<State2, Event>` for `State1`. Note that at this moment the current state is still `State1`.
* Set the state to `State2`.
* Call `OnEnter<State1, Event>` for `State2`.

### Event
An event is simply any structure or a class that might or might not contain any information. It is used to alter the data or the state of the corresponding state machine.
### Guard
A guard or a trait is a functional object that is used to define the conditions for a transition or an action. It must define a function call operator that accepts a reference to the corresponding state machine as it's only argument and should return `bool`. 

Example:
```c++
struct Object : csm::StateMachine<Object, ObjectState>
{
  struct Guard{ 
    bool operator()(const Object&){ return ...; } 
  };
};
```
### Action
An action is a functional object that is used to change the data of the corresponding state machine object. It must define a function call operator that accepts a reference to the object and the event that triggered it. It also must return `void`.

Actions are applied **before** transition checks.

Example:
```c++
struct Object : csm::StateMachine<Object, ObjectState>
{
  struct Action{
    template<class Event>
    bool operator()(Object&, const Event&){ /* do some stuff */ }
  };
};
```
### Transition table
A transition table defines the rules of an object's state transitions. It must be declared in any class inheriting from `csm::StateMachine`. A transition table can contain one or more entries, with each of them representing a set of conditions leading to some single state. A general structure of a single entry is:
```
(From<State1, ...> && On<Event1, ...> && If<Predicate1, ...>) ||
(From<State2, ...> && On<Event2, ...>) && If<Predicate2, ...>) ||
...
= To<TargetState>
```
The `From<> && On<> && If<>` represents a single statement of an entry, while such statements can be combined using the `||` operator. `From` contains the source states of a single statement, `On` determines the events that can trigger the transition for this statement, and `If` is an optional construction that determines the conditions of the transition for the statement. If the `If` is omitted, the transition will occur unconditionally upon meeting the requirement of `From` and `On`.

The statements and entries are processed from top to bottom until the first statement which conditions are satisfied is found. If there are other statements that can also yield a posititive result, they will be ignored.

Example:
```c++
enum class ObjectState{ _1, _2, _3 };
struct Event1{};
struct Event2{};
struct Event3{};

struct Object : csm::StateMachine<Object, ObjectState>
{
  struct State1 : State<ObjectState::_1>{};
  struct State2 : State<ObjectState::_2>{};
  struct State3 : State<ObjectState::_3>{};  
  struct Guard1{ bool operator()(Object&){ return ...; } };
  struct Guard2{ bool operator()(Object&){ return ...; } };
  
  static constexpr auto TransitionRules{ csm::MakeTransitionRules(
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
Just as with the transition table, the rules are processed from top to bottom until the first matching rule is found, and comprised of one or more entries, which are in turn can contain one or more statements. The `If` is also optional, omitting it would result in unconditional application of the corresponding event. The difference is that `Do` can contain several actions.

Example:
```c++
enum class ObjectState{ _1, _2, _3 };
struct Event1{};
struct Event2{};
struct Event3{};
struct Event4{};

struct Object : csm::StateMachine<Object, ObjectState>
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
  
  static constexpr auto ActionRules{ csm::MakeActionRules(
        On<Event1> ||
        On<Event2> && If<Guard> = Do<Action1>
        On<Event3, Event4> = Do<Action1, Action2>
  )};
};
```
## Predicate wrappers and convenience typedefs

Both transition tables and action rules share the same `If` statement syntax. The barebone `If` checks that all of the guards return `true`, which is not always what is required, so `csm` provides several convenience predicate wrappers and typedefs defined in `csm::SyntaxDefinitions`.

### Predicate wrappers
* `Not<P>` negates the result of the underlying predicate
* `All<P1, ...>` checks that all of the provided predicates yield `true`
* `Any<P1, ...>` checks that one or more of the provided predicates yield `true`
* `None<P1, ...>` checks that none of the provided predicates yield `true`

### Convenience typedefs
* `IfNot<P>` is equivalent to `If<Not<P>>`
* `IfAny<P1, ...>` is equivalent to `If<Any<P1, ...>>`
* `IfNone<P1, ...>` is equivalent to `If<None<P1, ...>>`

All of the wrappers can be nested, which allows for constructions like `Any<Not<...>, All<...>>` etc.
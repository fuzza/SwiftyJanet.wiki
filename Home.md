
## Actions
Currently any object that conforms to Equatable protocol could be used as an action

## ActionState
Action State is and enumeration that state of action's execution. It could have one of four states:
`start`, `progress`, `success`, `error`. 
Each state holds an action and could contain some metadata specific for this state.

## ActionService protocol
It's a type-erased wrapper over specific Janet Service. 
Janet works with all services using this protocol independent from their types. It allows to trick Swift's type system and use single reactive pipeline for all actions.

## TypedActionService
Generic protocol that represents specific ActionService implementation. 
It has `associated type` that specifies exact action being processed by this service. 
There is an extension for TypedActionService that adds default implementation of ActionService's `send`, `cancel` and `acceptsAction` methods. 
Default implementation performs actions typecasting and provides a simple matching for supported action based on protocol's associatedtype.

## ActionHolder
Since service could contain some logic that needs to modify action in some manner, there is an ActionHolder struct that simply holds two actions:
- origin action is needed to determine whether ActionState returned from service is match to action that was sent
- modified action - exact action that was executed by service
When we are talking that Service works with *action* we actually mean *ActionHolder*

## ActionPair
Actual that is retrieved from server should contain ActionHolder to determine `which` action was processed and ActionState to determine `what` happened with this action. 
ActionPair is a type alias for tuple from these two elements. 
Services report about their execution by sending ActionPairs.

## ActionServiceCallback
Provides set of callback methods used by services to report about action results
It's reponsible for building correct ActionPairs and sending it to shared pipeline.

## SharedPipeline
Shared pipeline is a PublishSubject that aggregates results of execution for all actions in scope of single Janet instance.

## Janet
Main class that is responsible for mediation between actions and services.
It creates SharedPipeline, creates ActionServiceCallback with pipeline and injects it to all ActionServices passed to Janet instance via constructor.

# Interaction
Client code interacts with Janet by sending Actions and observing ActionState
Janet interacts with Services by sending ActionHolders and
Services interact with Janet by sending ActionPairs to SharedPipeline via ActionServiceCallback
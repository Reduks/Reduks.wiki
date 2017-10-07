## Introduction

Reduks is an implementation of redux concept, with it you can create stores, states, actions and middlewares in a easy way to apply in your Kotlin applications architecture. We wrote this wiki to introduce examples of each Reduks components.

## State

States can be anything like data classes, objects, interfaces, it depends what you want to develop. In Reduks we just follow the concept of states, then you don't need to worry about some kind of inheritance.

##### Example

```kotlin
data class ReduksState(val name: String = "")
```

## Action

In Reduks we can create actions in two different ways, but using the same Kotlin component: sealed classes.
<br>
First of all we can create an action like all redux libraries that we've already seen does, create some type to identify the action and check this type in a reducer implementation.

##### Example

```kotlin
sealed class ReduksActions : Action<ReduksState> {
  
  object AddName : ReduksActions()
  class AddOtherName(val name: String) : ReduksActions()
}

fun Any.store() : Store<ReduksState> = reduksStore {
  initialState = ReduksState("")
  initialReucer = { state, action -> when(action) {
    is AddName -> ReduksState("Bloder")
    is AddOtherName -> ReduksState(action.name)
    else -> state
  }}
}
```

This is a default way to create actions and reducers in all redux implementations, and we decided to follow these all concepts because we think it's important to let programmers build their redux architecture like javascript redux does, but Reduks also brings a new way to implement actions following the principle of single responsibility. Actions logic can be also defined in actions sealed classes.

##### Example

```kotlin
sealed class ReduksActions : Action<ReduksState> {
  
  object AddName : ReduksActions() {
    override fun action(state: ReduksState) : ReduksState = ReduksState("Bloder") 
  }

  class AddOtherName(val name: String) : ReduksActions() {
    override fun action(state: ReduksState) : ReduksState = ReduksState(name)
  }
}

fun Any.store() : Store<ReduksState> = reduksStore {}
``` 

When you call ``` reduksStore<ReduksState> {} ``` it automatically creates a store instance with that typed state instance, but its reducer is a bit different, it's an implementation that will check and execute that action logic automatically, doing that you don't need to worry about implement all action types and checking it, breaking the responsibility and letting code smaller.
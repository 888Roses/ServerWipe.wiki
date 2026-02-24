# `TimedAction`
Timed actions are a way of executing code at a given world time, thus also allowing for executing code in `x` ticks.

> [!IMPORTANT]
> All of those methods are **Server Side Only**! Executing on client side will be ignored.
> Codecs are not meant to sync between server and client side, but instead to save the actions when leaving and loading the server.

## Creating a `TimedAction`
Creating a timed action consists of two steps:
1. Creating a class implementing `TimedAction` with a CODEC.
2. Registering the timed action in the serializer.

### 1. Creating the class
This could be a `class` but for the sake of simplicity, we'll use a `record` instead:
```java
public record ExampleTimedAction(String messageToSend) implements TimedAction {
    @Override
    public MapCodec<? extends TimerCallback<MinecraftServer>> getCodec() {
        return null;
    }

    // Only called at the given time. The time variable here is just a reminder of when it was supposed to execute.
    @Override
    public void call(MinecraftServer server, Timer<MinecraftServer> events, long time) {
        // Sending the message in the console.
        ServerWipe.geode.logger.info("Message to send: {}", messageToSend);
    }
}
```

Let's now create the `MapCodec` for this timed action. This is very important because we need to be able to save the timed actions when leaving the server and load them back up when the server starts again.
Luckily, there is a method in `TimedAction` making the creation of `MapCodec` for timed actions very easy.
```java
public static final MapCodec<ExampleTimedAction> CODEC = TimedAction.createCodec(
        // Similarly to how you save data in cardinal components api, we write everything in a WriteView which will be converted
        // to a NbtCompound and serialized using Codecs.NBT_ELEMENT.
        (ExampleTimedAction timedAction, WriteView writeView) -> writeView.putString("messageToSend", timedAction.messageToSend()),
        // Reading is a bit different than writing, as in we don't use a ReadView since we can't have access to the DynamicRegistryManager.
        // Instead we simply read from the saved NbtCompound directly.
        (NbtCompound nbtCompound) -> new ExampleTimedAction(nbtCompound.getString("messageToSend", "Couldn't load messageToSend!"))
);
```

The final class should look like:
```java
public record ExampleTimedAction(String messageToSend) implements TimedAction {
    public static final MapCodec<ExampleTimedAction> CODEC = TimedAction.createCodec(
            (ExampleTimedAction timedAction, WriteView writeView) -> writeView.putString("messageToSend", timedAction.messageToSend()),
            (NbtCompound nbtCompound) -> new ExampleTimedAction(nbtCompound.getString("messageToSend", "Couldn't load messageToSend!"))
    );

    @Override
    public MapCodec<? extends TimerCallback<MinecraftServer>> getCodec() {
        return CODEC;
    }

    // Only called at the given time. The time variable here is just a reminder of when it was supposed to execute.
    @Override
    public void call(MinecraftServer server, Timer<MinecraftServer> events, long time) {
        // Sending the message in the console.
        ServerWipe.geode.logger.info("Message to send: {}", messageToSend);
    }
}
```

### 2. Registering
Registering the created `TimedAction` is the easiest part by far. In a dedicated index class, simply call `TimedAction#<T extends TimedAction>register(Identifier, MapCodec<T>)`:
```java
static void onInitialize() {
    TimedAction.register(geode.id("example_timed_action"), ExampleTimedAction.CODEC);
}
```

> [!IMPORTANT]
> The given `Identifier` is only important for registering the `TimedAction` and isn't used anywhere other than registration.

## Calling a `TimedAction`
Calling a timed action is very easy.

### Calling at a given world time
Let's first see how to call a timed action at a given world time. For that we'll use `TimedAction#addAtTime(World, Long, String, TimedAction)`.

#### `world`
The world in which the action should be executed.

#### `time`
The world time at which the action should be executed.
> [!IMPORTANT]
> This is **NOT** a delay. If you're looking for executing after a delay, see `TimedAction#add(World, Long, String, TimedAction)`.

#### `uniqueName`
A unique name for the action. This is the name used to cancel the action if necessary.

#### `action`
The `TimedAction` to execute.

#### Example
```java
TimedAction.add(world, 2000, "example_timed_action", new ExampleTimedAction("This message is logged when the world time is 2000!"));
```

### Calling after a delay
Calling an action after a delay is as simple as using `TimedAction#add(World, Long, String, TimedAction)` instead. The only notable difference between it and the previous method is the `delay`:

#### `delay`
The time before executing the action, measured in ticks.

#### Example:
```java
TimedAction.add(world, 20, "example_timed_action", new ExampleTimedAction("This message is logged when 1 second or 20 ticks after it was called!"));
```

## Canceling an action
To cancel an action, simply call `TimedAction#cancel(World, String)`:

#### `world`
The world in which the action is, and should be canceled.

#### `uniqueName`
The unique name of the action to cancel, passed when the `TimedAction` was executed.

#### Example:
```java
TimedAction.cancel(world, "example_timed_action");
```
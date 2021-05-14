## Overview ##

Preconditions allow you to have access control to your commands. They are ran as part of the command match finding stage and all preconditions must pass for a command to be deemed a candidate for execution.

In Oktane preconditions require a couple of components to work, it looks complicated but results in a lot of flexibility (suggested improvements to the system are welcomed however!).

## How It Works ##
A precondition is made up of 3 components;

1. An annotation
2. The precondition itself
3. A factory that turns that annotation into a precondition

The reason for the 3 components is due to limitations with Java annotations, ideally only the annotation would be necessary, but alas annotations can't implement interfaces nor have methods on them.

## Creating A Precondition ##

### The Annotation ###

First we need to create an annotation that will represent our precondition, this is quite simple and is just a normal Java annotation;

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
public @interface RequireUser {
    String value();
}
```

The `Retention` of the annotation must be such that Oktane can access it during runtime.

We can then add this annotation to our modules or command methods;

```java
public class MyModule extends ModuleBase<MyContext> {
    @RequireUser("Kieran")
    public CommandResult myCommand() {
        return nop();
    }
}
```

Modules that are annotation with a precondition make it such that that precondition is ran for all commands on that module.

### The Precondition ###

Now we need to create a class that implements the `Precondition` interface;

```java
public class RequireUserPrecondition implements Precondition {
    private final String requiredUser;

    public RequireUserPrecondition(String requiredUser) {
        this.requiredUser = requiredUser;
    }

    @Override
    public Mono<PreconditionResult> run(CommandContext context, Command command) {
        if (context instanceof MyContext myContext) {
            var result = myContext.user().equals(requiredUser)
                ? success()
                : failure("Only %s can execute this command!", requiredUser);

            return result.mono();
        }

        return failure("context must be of type MyContext").mono();
    }
}
```

This is a simple precondition that just checks that the executing user on our context is the one we required (the user defined in `RequireUser::value`). Preconditions aren't generic for the `CommandContext` type just to not have generics leak throughout the library code, however this could change in the future.

The `run` method will be called to invoke your precondition and depending on if the result is a success or failure will determine whether or not a command can be executed.

The `context` parameter is the current context used in your execution, and `command` is the current `Command` that we are evaluating whether or not we can execute it.

The `Precondition` interface provides some nice methods, `success`, and `failure` to make code a tad cleaner and more readable. The `PreconditionResult` interface provides a `mono` method to easily allow converting the result type to a `Mono<PreconditionResult>` without the need of `Mono.just`.

### The Factory ###

We now need to tell Oktane how to take our `RequireUser` annotation and produce the `RequireUserPrecondition`, we do this using a `PreconditionFactory`;

```java
public class RequireUserPreconditionFactory extends PreconditionFactory<RequireUser> {
    @Override
    public Class<RequireUser> supportedType() {
        return RequireUser.class;
    }

    @Override
    public void createUngrouped(RequireUser annotation, Consumer<Precondition> preconditionConsumer) {
        preconditionConsumer.accept(new RequireUserPrecondition(annotation.value()));
    }
}
```

There's a lot to unfold here, but it should be clearer with some explanation.

The `supportedType` method tells Oktane what annotation type the factory is for. 

There are then 2 methods, `createUngrouped` and `createGrouped`, you should override one of these (more on the difference between grouped and ungrouped later), looking at the `createUngrouped` the first parameter is our `RequireUser` annotation that has been found on our `CommandModule`/`Command` and the second is a `Consumer<Precondition> preconditionConsumer`, this looks scarier than it is! All you need to do is pass your created `Precondition` to `preconditionConsumer::accept`, this allows you to conditionally create any number of preconditions per annotation, and easily allow the usage of groups without wrapper types.

### Adding The Factory ###

Once your factory has been made it's as simple as doing the following to add it to the `CommandHandler`;

```java
var commandHandler = CommandHandler.<MyContext>builder()
    .withPreconditionFactory(new RequireUserPreconditionFactory())
    ...
    .build();
```

## Precondition Groups ##

It's not always desirable to have it so all conditions must pass to execute a command, sometimes you may want only 1 precondition to pass, Oktane allows you to do this using precondition groups. Creating a precondition group is as simple as overriding the `createGrouped` method on the `PreconditionFactory` instead of the `createUngrouped`. You'll notice that instead of the second argument being a `Consumer<Precondition>` it is now a `BiConsumer<Object, Precondition>`, the first argument of the consumer designates the "group" that a precondition will belong to, within a group only 1 precondition must pass for the group to pass. You can have as many groups as you want, every group must pass however. If you want to create an "ungrouped" precondition from the `createGrouped` method you just need to pass the `NO_GROUP` field as the group (this is equal to `""`). 

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
public @interface RequireUser {
    String value();
    String group();
}
```

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
public @interface RequirePermission {
    String value();
    String group();
}
```

```java
public class MyModule extends ModuleBase<MyContext> {
    @RequireUser(value = "Kieran", group = "owner or admin")
    @RequirePermission(value = "ADMIN", group = "owner or admin")
    public CommandResult myCommand() {
        return nop();
    }
}
```

```java
public class RequireUserPreconditionFactory extends PreconditionFactory<RequireUser> {
    @Override
    public Class<RequireUser> supportedType() {
        return RequireUser.class;
    }

    @Override
    public void createGrouped(RequireUser annotation, BiConsumer<Object, Precondition> preconditionConsumer) {
        preconditionConsumer.accept(annotation.group(), new RequireUserPrecondition(annotation.value()));
    }
}
```

and similar for the `RequirePermissionPreconditionFactory`.

## Repeatable Annotations ###

You may want multiple variations of the same annotation but with slightly different meta-data, which can be achieved via the `Repeatable` annotation. Oktane supports this and will call the factory `createX` method for each annotation on the repeatable so if you have;

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
@Repeatable(RequirePermissionRepeatable.class)
public @interface RequirePermission {
    String value();
}
```

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
public @interface RequirePermissionRepeatable {
    RequirePermission[] value();
}
```

then Oktane will get each `RequirePermission` from `RequirePermissionRepeatable::value` and call the appropriate `createX` method.

## Code Organisation ##

Preconditions need 3 (4 in the case of repeatable annotations) different classes, so this can very quickly produce a file explosion, so it is recommend to structure a precondition like the following;

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
@Repeatable(RequirePermissionRepeatable.class)
public @interface RequirePermission {
    String value();

    @interface RequirePermissionRepeatable {
        RequirePermission[] value();
    }

    class RequirePermissionPrecondition implements Precondition {
        ...
    }

    class RequirePermissionPreconditionFactory extends PreconditionFactory<RequirePermission> {
        ...
    }
}
```

to keep all the classes for a single precondition groups together.
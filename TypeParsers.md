## Overview ##

TypeParser's allow you to tell Oktane how to parse any arbitrary type as a command parameter.

## Creating A TypeParser ##

A TypeParser is just a class that implements `TypeParser` that handles some type, let's say `UserInfo`;

```java
public record UserInfo(String name, String role) {
}
```

```java
public class UserInfoTypeParser implements TypeParser<UserInfo> {
    @Override
    public Mono<TypeParserResult<UserInfo>> parse(CommandContext context, Command command, String input) {
        var split = input.split(";");
        if (split.length != 2) {
            return failure("Input must be of the form `name;role`").mono();
        }

        return success(new UserInfo(split[0], split[1])).mono();
    }
}
```

and to add it to the `CommandHandler` it's just;

```java
handler.withTypeParser(UserInfo.class, new UserInfoTypeParser())
```

now any command that takes a `UserInfo` parameter can be parsed.
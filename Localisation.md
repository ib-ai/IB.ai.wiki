Localisation simply refers to the process of translating text within an application to that of a user's preferred language. In IB.ai we achieve that with the `localiser` package, located at `/bot/src/main/java/com/ibdiscord/localisation`. The lang directory is located at `/bot/docker/lang/`.

# Process for adding a new language.

1. Duplicate the 'en' (English) directory, from `/bot/docker/lang/`
2. Rename it to the new language
3. Add the language to the `available_languages.json` file
4. Start translating line-by-line. Leave all English translations in place until a suitable foreign translation has been made

# Usage in-code

## Basics

To reference the main 'localiser' method (`public static String __(CommandContext commandContext, String key, String... variables)`), you should use `Localiser.__(context, "key.key", ...)`.

Currently we may have a command that replies to the user with "Consider it done.", like so:
```java
context.reply("Consider it done");
```

Using a localiser it may look like:
```java
context.reply(Localiser.__(context, "feedback.done"));
```

What this is doing internally is:
1. Finding the user's preferred language from the database (reason the context object is needed)
2. Looks in the JSON file 'feedback' (first half of the 'key' parameter)
3. Finds the string at the key 'done'. In this case, the string would be "Consider it done"
4. That value is returned as a string.

The JSON file that is queried can be found in the directory corresponding to the language of choice for the user. The names of the JSON files and the keys located within them are replicated across all of the different language directories. In the case of having Spanish and English options with the example above, the structure would look like:

```
lang/
  en/
    feedback.json
  es/
    feedback.json
```

Inside each feedback.json:
```json
{
    "done": "Consider it done.",
}
```

```json
{
    "done": "Considérelo hecho.",
}
```

If the user has Spanish as their preference, 'Considérelo hecho' would be sent once a command is successful.

The idea is that all Strings that are user-facing (including those in embedded messages) should at least be localised to English and found within the json files.

## Complexity

Some strings may have variables inside of them. These are slightly more complicated. For example, `Thank you, Pants, you are not a bot.` would look like this:
```json
{
    "thankUser": "Thank you, {0}, you {1} a bot.",
}
```

This example is a little contrived, but would look like this:
```java
context.reply(Localiser.__(context, "feedback.thankUser", 
        context.getMember().getUser().getName(), 
        commandContext.getMember().getUser().isBot() ? "are" : "are not"
));
```

or...
```json
{
    "userID": "Your user ID is: {0}.",
}
```

```java
context.reply(Localiser.__(context, "feedback.userID", context.getMember().getUser().getId()));
```
### Config Encoding

Make sure your configs are always being saved as UTF-8. The § symbol is often used for text formatting but will be turned into a � if the config is in the wrong encoding such as ANSI. We reccomend you avoid using § completely as it has caused other unreasoned issues and use & instead.

### Special symbols in configs

Symbols like ♂ and ♀ are known to confuse sponge api into thinking they are text formatting characters. There are probably numerous other unicode symbols that cause this that have been undetected as of now, so if you're getting errors such as below, you most likely put a character being confused as a text formatter.

```
at org.spongepowered.common.text.serializer.SpongeFormattingCodeTextSerializer.deserialize(SpongeFormattingCodeTextSerializer.java:74)
```

### Crates not initializing outside of creative mode

At the moment crates only can be placed in creative mode for some reason.
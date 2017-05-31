<img src="http://i.imgur.com/ZRN1RVN.png">

`Up to date for Version 1.1.1`
### [Item Explanation Video](https://www.youtube.com/watch?v=-H189_b-vMw&t=8m54s)

[See an example config here](https://github.com/codeHusky/HuskyCrates-Sponge/wiki/Config-Example#item-description)

# Starting Out 
Your first line in the config is always going to be `crates {`. This basically tells the parser that its looking at a HuskyCrates Config.
Your next line will include the name of your crate `<name of crate> {`. You can have as many crates as you want, which include as many items as you want inside of them with their own configurations.
# Items `{{`
Your item is an array; therefore, you must have `[]` between your lines. To initialize items for your crate, on the next line 
```
items=[ 
{
```
### Count `{{[{`
`count=<int>`

Your count dictates how many times the item will appear overall in the slider view, if all items are set to 1 then all items will appear equally.
### Format Version `{{[{`
`formatversion=1`

This is *absolutely necessary* to run your configs under version 1. Each item must include this.

### Damage `{{[{`
`damage=<int>`

This is an optional item value for damage.

## Huskydata `{{[{`
```
huskydata {
    reward {
```
**Inside husky data you have *two options* for rewards.** 
### 1. Item `{{[{{{`
If you're doing a basic item reward simply all you need to do is `type=item`.

There is optional tags `overrideRewardName=<"string">` which allows you to give an item given a different name, `overrideCount=<int>` which allows you to give more than one of that item, `treatAsSingle=true` allows you to still have the original grammar for the item just stating the item name and not the number given.

Close the brace `}` when you're finished on the next line.
### 2. Command `{{[{{{`
There are two requirements for a command:
1. `command="<valid sponge command> %p <item (if necessary)> <number of items (not necessary if 1)>"` 
3. `type=command` 

Secondly the optional field `treatAsSingle=true` allows you to still have the original grammar for the item just stating the item name and not the number given, in addition you can use `overrideRewardName=<"string">` to use a name other than the default item name.

Lastly you'll need to close the brace `}` on the next line.
### Weight (Probability) `{{[{{`
`weight=<decimal number>`

This determines the probability of a player getting an item in a crate, this is so you can make items that are naturally more rare harder to get from the crate. 

Lastly close the brace `}` on the next line

### ID `{{[{{`
`id="minecraft:<item>"` or `id="<plugin>:<item>"`

Give the item the proper identifier so that the plugin can properly give the user an item. If its a dud item, its common to just give `minecraft:dirt`
### Lore `{{[{{`
```
lore=[
"<some text describing the item>"
]
```

Lore describes the item the user gets showing in the tooltip/hint when hovering over the item in the menu. Lore is completely optional. Because lore is an array `[]` you can have multiple lines, they must be inside their own quotes. Make sure you close your bracket at the end otherwise you'll get a mean error.
### Name `{{[{{`
`name="<item name>"`

Simply give the item a name, you can use color codes using the & symbol to color the names in the game log. Close your brace `}` after this like

*If you want to add another item afterward place a colon right after the brace `,` and then on the next line open a brace `{`*

When closing a crate make sure you close the item array with a bracket `]`.

### Name `{{`
`name="<crate name>"`

Give your crate its displayed name, here you can give them colors using `&` symbol.
## Crate Options `{{`
Crates have many options including: keyID, particle1, particle2, spinnerOptions, type.

`options {`
Add this after name to add any options.
### KeyID `{{{`
`keyID="minecraft:<item>"` or `keyID="<plugin>:<item>"`

Change the item given to the player to open this crate.
### Particle Colors `{{{`
```
particle1 {
    color=[
        0,
        0,
        0
    ]
}
particle2 {
     color [
        0,
        0,
        0
    ]
}
```

Use this option to change the colors of the particles, minecraft only supports RGB colors, [click here to use the color picker](https://www.google.com/search?q=rgb+color+picker). Take the numbers from google and replace them in order.

### Spinner Options `{{{`

```
spinnerOptions {
    dampening=1.05
    maxClickModifier=0
    maxClicks=45
    minClickModifier=0
}
```

The current values here are the defaults. Changing the dampening would affect how quickly the clicks will reach the maxClicks. The higher the number the longer it will take to receive the item.

maxClickModifier and minClickModifier can allow your number of clicks to be randomized from your maxClicks in the range defined between these.

**If you did an option make sure you close your brace `}` before type.**

### Crate Types `{{`
`type=<view>`

At the moment the only view is Spinner.

After this close your brace `}`. From here you can either start another crate or close the config with another brace `}`.

If you made it here you successfully built a HuskyCrates config! Now that you have your config built check out the commands page in the sidebar if you haven't already. Go test your config, if you run into any problems make sure you check your syntax to make sure you didn't leave a brace or bracket without a friend or forgot a comma between items. The server console can help you in finding these issues as well by indicating the line in the config and the issue it has with it.
<img src="http://i.imgur.com/ZRN1RVN.png">

`Up to date for Version 1.4.0` This will get cleaned up soon ;3

# **New features with 1.4.0 configs**
1. **New Crate views!**

`Instant` - Is an instant reward "view", its not exactly a view because other than receiving the item the only thing that pops up is the reward message.

`Simple` - Basically Instant view but with a short GUI to display the item you won, it looks similar to Roulette view.

Remember, crate views are at the bottom of every crate.

2. **New lang{} Options!**

In addition to #1 in the 1.2.0 update you can now place `%prefix%` inside of your messages to display the prefix, this is now a requirement for your prefix to be displayed. If your `prefix=` has a space at the end you *do not* have a space after `%prefix%` in your message or vice versa.

Additional lang{} options for newly implemented virtual keys are as follows:


`withdrawInsufficient=<"">` When a player withdraws more from their virtual key bank than what they have. Can use `%amount%` & `%bal%`.

`withdrawSuccess=<"">` When a player successfully withdraws from their virtual key bank. Can use `%amount%`.

`depositSuccess=<"">` When a player deposits physical keys into their virtual key bank. Can use `%amount%`.

`vkeyUseNotifier=<"">` Notifies the player that they used a virtual key from their bank and notifies them of their balance. Can use %bal%.

3. **Free Crates!**

A new option for crates to be used without keys. Place `freeCrate=true` inside of crate options. In addition its *highly* suggested that you use `freeCrateDelay=<seconds>`, in case you didn't want people to abuse the crates. For instance you only wanted your players to open these crates once per day you set your time to 86400.

4. **Announcements!**

To activate your `rewardAnnounceMessage` in your lang options, simply place `announce=true` inside of `huskydata { reward {}}`. At the moment you're only able to activate this per item.

# **New features with 1.2.0 configs**
1. Where applicable, capital letters result in formatted text, lowercase have the formatting characters stripped resulting in plain white text. Options include:
```
%a - "a" or "an" depending on reward grammar
%R / %r - Reward name
%C / %c - Crate name
%P / %p - Player name
%K / %k - Key name
```
***
2. Lang options include overrides for the language used by default. The lang option can be used in three different places, over the whole entire plugin, inside an entire crate, or inside a specific item. If you wanted to have an entire crate to use custom lang but wanted a specific item to have its own, simply place the lang inside of huskydata and it will override the crate's. The three places langs can be placed are as shown: 

<img src="http://i.imgur.com/K3y2bgS.png">

The lang option has four different overrides

`prefix = "<>"`

The prefix is before the entire reward message, in front of the >>. **Prefixes must end with a space before closing the quotes.**

`rewardMessage = "<>"`

The rewardMessage, obviously the message used to describe the reward given to the player. You can use all formatting in the first new feature to give your custom messages the same formatting as the default messages.

`rewardAnnounceMessage = "<>"`

Same as rewardMessage, but a public announcement to players on the server.

*At the moment this is unusable until reward announcements are implemented, this can be set but won't do anything until version 1.3.*

`noKeyMessage = "<>"`

Message to the character to tell them they don't have a key for the specific crate. This wouldn't make sense to have on an item, so there's no reason to have one on an item.
***
3. NBT Tags! These are pretty self explanatory! (join the discord if you don't know what you're doing and we can probably help you)

***

### [Item Explanation Video](https://www.youtube.com/watch?v=-H189_b-vMw&t=8m54s)

[See an example config here](https://github.com/codeHusky/HuskyCrates-Sponge/wiki/Config-Example)

# **Starting Out**

**Very important:** Please make sure you save your config in UTF-8 encoding the *first* time you save! It will prevent a lot of potential problems for your config.

Check our [Known Issues page](https://github.com/codeHusky/HuskyCrates-Sponge/wiki/Known-Issues) to know of any common issues before they become an issue for you!

Your first line in the config is always going to be `crates {`. This basically tells the parser that its looking at a HuskyCrates Config.
Your next line will include the identifier of your crate `<crate id> {`. You can have as many crates as you want, which include as many items as you want inside of them with their own configurations.
### **Items** `crates{ crate_id {items=[] } }`
Your item is an array; therefore, you must have `[]` between your lines. To initialize items for your crate, on the next line 
```
items=[ 
{
```
### Count `crates{ crate_id {items=[ {} ] } }`
`count=<int>`

Your count dictates how many are given to a player at the time of rewarding.
### Format Version `crates{ crate_id{ items=[ {} ] } }`
`formatversion=1`

This is *absolutely necessary* to run your configs under version 1. Each item must include this.

### Damage `crates{ crate_id{ items=[ {} ] } }`
`damage=<int>`

This is an optional item value for damage.

### **Huskydata** `crates{ crate_id{ items=[ {} ] } }`
```
huskydata {
    reward {
```
**Inside husky data you have *two options* for rewards.** 
### 1. Item `crates{ crate_id {items=[ { huskydata { reward {} } ] } }`
If you're doing a basic item reward simply all you need to do is `type=item`.

There is optional tags `overrideRewardName=<"string">` which allows you to give an item given a different name, `overrideCount=<int>` which allows you to give more than one of that item, `treatAsSingle=true` allows you to still have the original grammar for the item just stating the item name and not the number given, `announce=true` allows you to utilize custom announcement messages for this specific item.

Close the brace `}` when you're finished on the next line.
### 2. Command `crates{ crate_id{ items=[ { huskydata { reward {} } ] } }`
There are two requirements for a command:
1. `command="<valid sponge command> %p <item (if necessary)> <number of items (not necessary if 1)>"` 
3. `type=command` 

Secondly the optional field `treatAsSingle=true` allows you to still have the original grammar for the item just stating the item name and not the number given, in addition you can use `overrideRewardName=<"string">` to use a name other than the default reward name inside the crate, `announce=true` allows you to utilize custom announcement messages for this specific item.

### Optional: overrideItem `crates{ crate_id{ items=[ { huskydata { reward { overrideItem {} } } ] } }`

If you want your item to be displayed as something else inside your crate use overrideItem. It has the same format as the area outside of huskydata, for example:

```
overrideItem {
    id="minecraft:diamond"
    count=1
    name="HuskyCrate Diamonds"
    lore=[
        "Some cool diamonds"
    ]
}
```

***

Lastly you'll need to close the brace `}` on the next line.

### Weight (Probability) `crates{ crate_id{ items=[ { huskydata {} ] } }`
`weight=<decimal number>`

This determines the probability of a player getting an item in a crate, this is so you can make items that are naturally more rare harder to get from the crate. 

*Note: This is a possible location for lang if you want to give a single item its own reward messages.*

Lastly close the brace `}` on the next line

### NBT Tags `crates{ crate_id{ items=[ {} ] } }`
```
nbt {
    your_fancy_tag {
        your_fancy_feild = <your_fancy_value>
    }
}
```

To use NBT tags with husky crates simply put all the necessary tags in the proper format either being strings, integers, doubles, floats, ids, etc.

### ID `crates{ crate_id{ items=[ {} ] } }`
`id="minecraft:<item>"` or `id="<plugin>:<item>"`

Give the item the proper identifier so that the plugin can properly give the user an item. If its a dud item, its common to just give `minecraft:dirt`
### Lore `crates{ crate_id{ items=[ {} ] } }`
```
lore=[
"<some text describing the item>"
]
```

Lore describes the item the user gets showing in the tooltip/hint when hovering over the item in the menu. Lore is completely optional. Because lore is an array `[]` you can have multiple lines, they must be inside their own quotes. Make sure you close your bracket at the end otherwise you'll get a mean error.

### Enchants `crates{ crate_id{ items=[ {} ] } }`

```
enchants {
    <enchantment>=<int>
}
```

Simply put, place this in any item you want enchanted with the type of enchantment and the level. Of course, this is optional.

### Name `crates{ crate_id{ items=[ {} ] } }`
`name="<item name>"`

Simply give the item a name, you can use color codes using the & symbol to color the names in the game log. Close your brace `}` after this like

*If you want to add another item afterward place a colon right after the brace `,` and then on the next line open a brace `{`*

When closing a crate make sure you close the item array with a bracket `]`.

### Crate Display Name `crates{ crate_id{} }`
`name="<crate name>"`

Give your crate its displayed name, here you can give them colors using `&` symbol.

*Note: Anywhere inside {{ you can place lang options in case you want crate specific reward messages or no key messages.*

### Crate Options `crates{ crate_id{} }`
Crates have many options including: keyID, particle1, particle2, spinnerOptions, type.

`options {`
Add this after name to add any options.
### KeyID `crates{ crate_id{ options{} } }`
`keyID="minecraft:<item>"` or `keyID="<plugin>:<item>"`

Change the item given to the player to open this crate.

### CrateBlockID `crates{ crate_id{ options{} } }`
`crateBlockID="minecraft:<Block>"`

Changes the valid block for a crate to be placed with.

### Particle Colors `crates{ crate_id{ options{} } }`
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

### Spinner Options `crates{ crate_id{ spinnerOptions{} } }`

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

### Crate Types `crates{ crate_id{} }`
`type=<view>`

There are two view types, `spinner` and the `roulette` view.

*Spinner View* - Traditional HuskyCrates view, similar to CS:GO case. Items scroll randomly until an item is picked, spinner [view is customizable](https://github.com/codeHusky/HuskyCrates-Plugin/wiki/Writing-Your-Config#spinner-options-)

<img src="http://i.imgur.com/FvcjkZm.png" width=350>

*Roulette View* - Basically works like a roulette, you have 10 seconds to make a selection, weight still affects how often items appear.

<img src="http://i.imgur.com/MkGcvmF.png" width=350>

After this close your brace `}`. From here you can either start another crate or close the config with another brace `}`.

**Very important:** Please make sure you save your config in UTF-8 encoding the *first* time you save! It will prevent a lot of potential problems for your config.

If you made it here you successfully built a HuskyCrates config! Now that you have your config built check out the commands page in the sidebar if you haven't already. Go test your config, if you run into any problems make sure you check your syntax to make sure you didn't leave a brace or bracket without a friend or forgot a comma between items. The server console can help you in finding these issues as well by indicating the line in the config and the issue it has with it.

Your HuskyCrates config will include positions of crates once you place them on your map, deleting these will remove the crate from your map, so be careful when editing your config if don't want to lose your positions.
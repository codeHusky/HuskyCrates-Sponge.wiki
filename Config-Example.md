`Up to date for Version 1.5.0`
[Download for config example](https://drive.google.com/open?id=0B9SAShULWc5VeEoyeEIxUDdNNkk)

Check our [Known Issues page](https://github.com/codeHusky/HuskyCrates-Sponge/wiki/Known-Issues) to know of any common issues before they become an issue for you!

It's recommended that you download this instead of copying it in your text editor mostly because of encoding problems. UTF-8 is *required* for HOCON.
```
crates {
    command {
        items=[
            {
                count=1
                formatversion=1
                huskydata {
                    lang {
                        rewardAnnounceMessage="%p got a pretty neat %r from %c!"
                        rewardMessage="Holy crap its %a %r."
                    }
                    rewards=[ 
                        {
                            type=item
                        }
                    ]
                    overrideRewardName="Secret Diamond Box"
                    weight=1000
                }
                id="minecraft:spawn_egg"
                lore=[
                    spoopy
                ]
                name=eggy
                nbt {
                    EntityTag {
                        id=Cow
                    }
                }
            },
            {
                count=2
                damage=3
                formatversion=1
                huskydata {
                    rewards=[ 
                        {
                        type=item
                    }]
                    overrideRewardName=BLAM
                    weight=1
                }
                id="minecraft:planks"
                lore=[
                    Speakerbox
                ]
                name=BLAM
            },
            {
                count=3
                formatversion=1
                huskydata {
                    rewards=[ 
                        {
                        command="crate key command %p"
                        type=command
                    }]
                    overrideRewardName="be a sore loser"
                    weight=1
                }
                id="minecraft:stone"
                lore=[
                    "try again BOI"
                ]
                name="&4be a sore loser"
            },
            {
                count=4
                formatversion=1
                huskydata {
                    rewards=[ 
                        {
                        command="say meh"
                        type=command
                    }]
                    overrideRewardName=trash
                    weight=1
                }
                id="minecraft:dirt"
                lore=[
                    "10 Minecraft Diamond"
                ]
                name=trash
            }
        ]
        lang {
            noKeyMessage="This isn't a plebian level crate."
            rewardAnnounceMessage="%p won %a %r from the best crate ever!"
            # optional
            rewardMessage="You won %a %r from the best crate ever"
        }
        name="&3Command Crate"
        options {
            # optional
            keyID="minecraft:dirt"
            particle1 {
                color=[
                    0,
                    255,
                    0
                ]
            }
            particle2 {
                color=[
                    255,
                    0,
                    255
                ]
            }
        }
        spinnerOptions {
            # optional
            # default (1.05)
            dampening=1.025
            # default is zero for min and max
            maxClickModifier=3
            # default 45
            maxClicks=100
            minClickModifier=-3
        }
        type=Spinner
    }
}
lang {
    noKeyMessage="You need a key for this %c..."
    prefix="&4CRATE "
    rewardAnnounceMessage="%p won %a %r from a neato %c!"
    rewardMessage="Wow you won %a %r from a fancy %C!"
}
```
# Item Description
```
{
  ##Display, but by default also reward item.
  id="minecraft:planks"
  count=1
  formatversion=1
  damage=3 # jungle wood i believe
  huskydata{
    weight=10 #higher weight = higher chance

    ##for commands...
    reward {
      type="cmd"
      command="/give %P diamond 500"
      overrideRewardName="Huge Load of Diamonds!"
      treatAsSingle=true
    }

    ##for items...
    reward{
      type="item"
      ##optional customization
      overrideCount=16
      treatAsSingle=true 
      overrideRewardName="Medium Pack of Diamonds" #e.g. the player is rewarded

      ##if you want a different reward item than your display item...
      overrideItem {
        id="minecraft:diamond"
        count=16
        name="HuskyCrate Diamonds"
        lore=[
          "Legend has it, these diamonds have been passed down from generation to generation."
        ]
        ##overrideItems are parsed like standard items, so anything you can do with a display item you can do with overrideItems.
        ##The only difference is that reward items don't have huskydata. That's parsed seperate.
      }
    }
  }
  #commented out values aren't implemented if i recall correctly
  ## Below are optional values you would use if you wanted to have some fun. ##
  #damage=0
  #unbreakable=false
  name="&5woah so cool :)"
  lore = [
    "&9Blue!!!"
  ]
  enchants {
    sharpness=255 #sharpness lvl 255
  }
  #attribute modifiers not implemented, not sure what they are
  #skullowner="lokio27"
  #life=6000 # 5 minutes before despawn
  #hideflags=1-63
  #candestroy=[
  #  "minecraft:stone"
  #]
  #pickupdelay=0 #instant pickup
  #generation=0 #original
}
```
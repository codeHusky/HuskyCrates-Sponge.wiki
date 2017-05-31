`Updated for Version 1.1.1`
```
crates {
    command {
        items=[ #relatively self-explanatory item format
            {
                count=1
                formatversion=1
                huskydata {
                    reward {
                        command="give %p minecraft:diamond 10"
                        overrideRewardName="Diamond Box"
                        type=command
                    }
                    weight=1
                }
                id="minecraft:stone"
                lore=[
                    "10 Minecraft Diamond"
                ]
                name="Diamond Box"
            },
            {
                count=2
                formatversion=1
                huskydata {
                    reward {
                        overrideRewardName=BLAM
                        type=item
                    }
                    weight=1
                }
                id="minecraft:planks"
                damage=3
                lore=[
                    Speakerbox
                ]
                name=BLAM
            },
            {
                count=3
                formatversion=1
                huskydata {
                    reward {
                        command="crate key command %p"
                        overrideRewardName="be a sore loser"
                        type=command
                    }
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
                    reward {
                        command="say meh"
                        overrideRewardName=trash
                        type=command
                    }
                    weight=1
                }
                id="minecraft:dirt"
                lore=[
                    "10 Minecraft Diamond"
                ]
                name=trash
            }
        ]
        name="§3Command Crate"
        options {#optional configuration
            keyID="minecraft:dirt" # Custom crate key ID, must be valid or will cause issues.
            particle1 {
                color=[# red,green,blue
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
        spinnerOptions { #this whole block is entirely optional
            dampening=1.025 #Overrides the dampening from the default (1.05)
            maxClickModifier=3 #min and max are not both required, note that if not defined they will default to zero.
            maxClicks=100 #overrides the maxClicks from the default (45)
            minClickModifier=-3
        }
        type=Spinner
    }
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
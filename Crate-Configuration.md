# Explanation Video
https://www.youtube.com/watch?v=-H189_b-vMw

# Required Formula
- crates
  - crate id (this is the crate id the command info refers to)
    - items (array of items following item format)
    - name (display name of crate)
    - type (type of crate interface)

# Example Working Configuration (as of v1.0.0)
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

### Valid Crate Types
- Spinner

*More details about the item format can be found [here](https://github.com/codeHusky/HuskyCrates-Sponge/blob/master/NEW%20ITEM%20FORMAT.md).*
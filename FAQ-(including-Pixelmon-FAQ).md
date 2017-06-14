`Up to date for v1.5.0`
*Please check known issues before this page.*
# Frequently Asked Questions



---
### Help, my holograms and particles have sunken a block down from my crate!
---
<img src="http://i.imgur.com/1p3uICn.png" width="700px">

If this looks familiar, besides the red reload message, try running `/sponge plugins reload`. If you get an error notice from HuskyCrates, check your console. Do what it suggests. Chances are, your config wasn't written properly, which is causing everything to break.


---
### How do I use Pokemon sprites as display items?
---
It's actually kind of simple.
1. Set your display id to "pixelmon:pixelmon_sprite"
2. Create `nbt{}`
3. Place `SpriteName="pixelmon:sprites/pokemon/006"` inside of `nbt{}`
   - If done properly, you should have something like this. 
      ```
      id="pixelmon:pixelmon_sprite"
      nbt {
          SpriteName="pixelmon:sprites/pokemon/006"
      }
      ... other item stuff like huskydata...
      ```
4. Reference [this site](http://pixelmon.wikia.com/wiki/Available_Pok%C3%A9mon) for the numbers (e.g. the 006). Replacing "pokemon" with "shinypokemon" will give you the shiny version.


---
### Can I make a Pokemon statue into a crate?
---
Yes.
Below are some tips for using HAL. Feel free to make suggestions for additional tips to add to this list.


***


* ### Learn the mod with vanilla assets. Don't jump straight into using asset mods like Warhammer, Halo, or Starwars.

Using those requires a bit more additional setup or disabling some settings for those mods. That of which, when not done just right, grinds everything to a halt and becomes very difficult to know if something isn't configured correctly, something is incompatible, etc.

* ### The mod is centered around the vanilla assets.

The only asset packs that I'm aware of that have a preset configuration (that is likely out of date) for what units can do what is RHS and CUP. Even then, the RHQ lists for those assets are likely out of date.

* ### This Discord is probably the best resource short of a guide by NinjaRider himself.

The probability of the answer to any question you could ask here has likely been asked before. Use Keywords like "Resupply", "Transport", or "RHQ" for best results. If you still can't find an answer after searching or your need is more niche, drop what you're going for or what your issue is in [Issues List](https://github.com/RockDood/NR6-HAL/issues). We have a few different people around that have been around at this point to be able to answer questions when they have a chance.

* ### Keep your usage of HAL broad and largely leave it to do it's own thing.

HAL works best when it has just a few things to focus on. *Technically,* HAL could have enough objectives to cover a map, but the more objectives you have, the more groups you would need to have it feel "alive" which increases server strain and also greatly increases HAL's order cycle from around 3 minutes at 30 units per cycle to upwards of 10-11 minutes at 100 units per cycle. Just assume that every 10 units is timed to be about 1 minute to process for the next cycle of orders. Keep in mind that this timer does *not* start until the current cycle finished. A full round of orders to the next looking like `Start issuing orders > Finish giving orders > Process data for decisions for next cycle (This is the delay that I speak of) > Repeat`. This is almost accounted for with `Fast Orders`, but this could also lead to groups never receiving orders instead of just being delayed.

* ### See what works. Trial and Error is the best thing you can do to learn this mod.

If you set everything up and stuff just isn't working as intended, just scrap it and start over. Build it back bit by bit. See what was added that broke HAL's behavior. That is largely how any of the quirks of HAL have been identified and placed in the #bug-reports channel in the [NR6 Discord](https://discord.gg/7z5je2zQGw).
Starting in **1.21,** music discs in Minecraft are now _data-driven,_ which means you can now add records with custom songs to your world without any mods at all!

As a result, the packs generated via the [Fox Nap Resource Pack Generator](https://github.com/OpenBagTwo/FoxNap?tab=readme-ov-file#resource-pack-generator) _don't actually need_ the mod to be used in your world! Simply put the generated datapack (default name: `FoxNapDP.zip`) into your world's `datapacks` folder, the resource pack (default name: `FoxNapRP.zip`) into your instance's `resourcepacks` folder, and you'll be able to give yourself custom items in your world that will play your songs in a jukebox (you can see an example of that behavior [here](https://www.youtube.com/watch?v=arbQtUyVsPs&t=46s)).

Note that the generated datapacks do not [currently](https://github.com/OpenBagTwo/FoxNap/issues/16) provide any way to obtain such items in survival, but the command for doing so is structured as follows:

```mcfunction
give @s minecraft:golden_apple[jukebox_playable={song:"foxnap:track_1"}]
```

Note further that, in this example, the item you receive isn't a music disc, but it will still play in a jukebox, as shown below:

![Jukebox playable golden apple](https://github.com/OpenBagTwo/FoxNap/assets/66568922/a1392f6f-3c92-4fda-991a-91c52f59739f)


## Further Information
- https://www.youtube.com/watch?v=arbQtUyVsPs
- https://minecraft.wiki/w/Item_components



<p align="center" dir="auto"><a href="https://"><img src="https://img.shields.io/badge/1.19.2%20Modpack%20variant%20status-In%20progress-EB459E"></a> <a href="https://"><img src="https://img.shields.io/badge/1.18.2%20Modpack%20variant%20status-Public%20Beta-8847ff"></a></p>

<p align="center" dir="auto"><a href="https://"><img alt="Discord" src="https://img.shields.io/discord/734146194397200424?color=%235865F2&label=Discord&logo=discord&logoColor=%23FFFFFF"></a></p>

Welcome to the Finality modpack wiki!
This wiki is currently a work in progress and many updates will be made over time. Changelogs, recipes and tips are going to be located on the RIGHT side of your screen!

Also, you can check the Trello page here to see our progress on the modpack: https://trello.com/b/60JjUmBh

| Entry Name | Description |
| ------------ | ---------- |
| Modpack Help & Advice | General help oriented towards beginners new to modded Minecraft. |
| Contributors | People who have helped or contributed to the development of this modpack. |

***


# Modpack Help & Advice
I will write down more tips here as time goes on.
* Thanks to Mystical Agriculture, everything is significantly easier to acquire. Build and create to your heart's desire!
* Keep any black dye you have for use later... JEI will show you what Black Iron is used for.
* The endgame was made with the expectation that you have figured out how to fully automate everything with Create.
* Dungeons and other structures may be very rewarding! Exploration is recommended.
* Enigmatic Legacy is a double edged sword. READ the tooltips.

## Endgame Progression
There are multiple paths that you can take. You can check the recipes in JEI's search menu.

* You can make the Ultimerite set which then evolves into the Creativerite set.
* You can make ProjectE's Gem armor and Red Matter tool set.
* You can make Avaritia's Infinity armor set which provides permanent Night Vision and Speed on top of the god mode protection from the Creativerite set.
  * Avaritia's tools are also more powerful, but also more destructive. The pickaxe alone mines a 16x9x16 area alone when you Shift + Right click to change it into a hammer, so be careful while using it.

# Music Credits
Please check out Cjbeards, very awesome music! [Cjbeards music is free use as mentioned here](https://docs.google.com/spreadsheets/d/1ZTM7nf4Uia19c-NQheqPnLAk1Bs6NS6XZiLt7Mk4Z1Q/edit#gid=0), but please check his [channel on YouTube.](https://www.youtube.com/channel/UCarvKz1XSCON68oeSZ1mlkg) I do not own any of his work or music. 
* [menu1.ogg] [Heart of the Wicked - Cjbeards](https://youtu.be/ZsKEZUgKaXg) {You may recognize this from FTB Legend of the Eyes.}
* [menu2.ogg] [From the Shadows - Cjbeards](https://youtu.be/m2IA-rXEKPk)
* [menu3.ogg] [Cubeponk - Cjbeards & Fayr](https://youtu.be/Id2LUBrnHh4)
* [menu4.ogg] [Mirror Mirror (Instrumental) - Cjbeards](https://youtu.be/u91uppHLfS4)

# Contributors
People developing the modpack:
  * CelestialAbyss
    * Currently it is technically just me... It's also unfortunate to say that I might not be able to accomplish everything I wanted to with my modpack but I'll try to the best of my ability. Also, the modpack icon and animated black hole among other assets like the title and retextures are made by me using paint.NET or Blender or a combination of the two. The main menu animation took *forever* to render on my GTX 1660 Ti, even with the newest changes to the Cycles rendering engine so it might be a while before I try and tackle the suggestions that were said in the Create Discord server.

As for people who *helped* me in the process of developing the modpack there's quite a few:
* squoshi 
  * Check out their modpack Magna here: https://www.curseforge.com/minecraft/modpacks/magna
  * A personal note to squoshi: You'll probably never see this but sorry for annoying you (if I did)
* Reveter
  * Thank you for providing the following script when KubeJS wasn't respecting NBT tags of Patchouli books:
```js

onEvent('item.tooltip', event => {
    event.addAdvanced('patchouli:guide_book', ((item, advanced, text) => {
        if (!item.hasNBT()) return;
        if (item.nbt['patchouli:book'] == 'patchouli:tome_of_finality') {
            text.add(Component.lightPurple("Hi! Please craft this book, it's important. - Overseers of Finality"))
        }
    }))
})
```
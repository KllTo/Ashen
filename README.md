# Aetherfall: Ashen Ascent

A two-player dark fantasy action RPG that runs in the browser, on PC and phone. Seven classes: Knight, Mage, Paladin, Assassin, Dark Mage, Necromancer and Tamer.

## Play together

1. Open the game's web address.
2. Choose **Host online game**, then press **Send invite link**.
3. Your friend opens the link and joins your room. No account is needed.

Your friend can also choose **Join online game** and type your room code.

## How online play works

The two browsers connect directly to each other (WebRTC). The free PeerJS service is only used to introduce them. If a connection fails, one of the networks may block direct connections: try mobile data or another Wi-Fi.

## Co-op difficulty

With two players, monsters and bosses are tougher, hit harder and are harder to stagger. Bosses answer a second hero most of all, whether it is a friend or an AI: more than twice the life, harder hits, shorter warnings, faster movement, and they spring at whoever stands furthest away. If someone joins or leaves in the middle of the fight, the boss changes a moment later and keeps its wounds. After the last boss both heroes can go straight on into the next New Game+. Each one adds a torment for the pair, seven in all, and after that they deepen without end.

## Picture quality

The game needs WebGL 2 for its full picture and falls back to a simpler one without it. It measures how fast each device draws and adjusts the resolution by itself to hold the frame rate. The pause menu has a **Picture** setting (automatic, sharpest, smoothest) and an FPS counter.

If the 3D looks wrong on a device, pause the game: the last line of the menu names the kind of 3D in use, the picture size, the frame rate, the graphics chip and, if something was switched off, the reason. **View** switches between 3D and 2D.

Every depth is lit by its own fires. Their light and the shadows it throws are worked out once, while the depth loads, so many fires cost no more per frame than one. A mist softens the far distance.

The life and mana bars step back while nothing happens and grow clear again in a fight. Pause menu, **Bars**: light, medium or solid.

Blood stays where it lands: it settles into the joints of the stones, runs down walls and pillars, soaks into snow, thins out in the rain and is carried on by the heroes' boots.

## Skills

Each class has its own matter: steel and dust for the Knight, fire and frost for the Mage, golden light for the Paladin, black smoke with a red edge for the Assassin, violet threads in the dark for the Dark Mage, green soul-fire for the Necromancer and three claws for the Tamer. Blows crack the ground, throw chips and leave smoke and small flames. How much of this is drawn follows the picture setting, with a fixed limit per frame.

### Skill roads

At levels 4, 8, 12, 16 and 20 a hero chooses one of two branches for a skill or the ultimate. Seven classes have 42 branches between them, and each skill branch splits once more. The choice opens when a fight is over; the whole tree is under **Skill tree** in the pause menu. Choices are saved with the hero.

### Skills that evolve

In nine of the darker depths, using the same skill again and again (3 to 5 times, with no other skill between) turns it into a dark form of its own for 16 seconds.

## AI partner

Press **O** on the character screen (phone: ULT) to let an AI play the second hero, alone or while you wait in an online room. Pause to call one, change its class or send it away. It answers link skills, gives up its place when a friend joins, and can play a friend's hero after they drop out. A game with an AI is saved like a game you play alone.

## Sound

All sound effects are made in the browser when the game starts, so there are no sound files to download. Pause menu, **Sound effects** and **Music**: off, low, medium or high.

On a phone, tap an item, card or merchant offer to pick it and tap it again to equip, take or buy it. The buttons beside the panel (EQUIP, SELL, SELL COMMON, CLOSE) do the same. A player who joined online chooses with the stick and these buttons.

Phones start with a lighter 3D picture. If the graphics driver restarts in the middle of a game, the game goes on in 2D and 3D comes back by itself, one level lighter; a session that ended suddenly also starts one level lighter the next time.

## Saves

Saves are kept in each player's browser, separately for solo, co-op on one device and online games. In online games both players keep a copy, so either can host it again later from **Continue**.

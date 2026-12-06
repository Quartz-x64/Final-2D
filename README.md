# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
After adding the KickLeft and KickRight objects, items were just getting pushed by the cat instead of kicked, and my points never went up. I added Debug.Log calls and found that Player.Kick() was turning on the kick objects, but KickAttack.OnTriggerEnter2D() never fired. In the Scene view I saw why: the kick Box Collider 2D was completely inside the Player's own collider, so the cat's body pushed the item away before it could ever touch the kick trigger. I moved and resized both kick colliders so they stick out past the Player's collider. After that, Kickable.Kick() launched the item and GameController.Kicked() updated the points like it was supposed to.

### Milestone 2
When I set up the explosion VFX, it played once right when the game started and then never again, even when kicked items crashed into things. At first I thought Kickable.Explode() wasn't being called. Then I realized the _explosionVfxPrefab field on my items was pointing to the Explosion object in the Hierarchy, not the prefab asset. That object played as soon as the scene loaded, and its TimedDestroy script deleted it after a second, so every item was left with a missing reference and Instantiate() had nothing to spawn. To fix it, I deleted the Explosion from the scene and dragged the prefab from my Prefabs folder into the _explosionVfxPrefab field. Now each kicked item spawns its own explosion when it hits something.

## Playtesting Reports
### Milestone 1
#### Report 1
Game Developer: Qishu Huang
I really enjoyed playing this katamari game. The first thing that stood out was the environment. The whole map has a bright, candy-colored palette, and the models are clean and simple, which gives the game a cohesive and charming look. The controls felt smooth: WASD and the arrow keys move the player, and SPACE jumps, with no double jumping or jumping mid-fall. The katamari only picks up items smaller than itself, and each collected item sticks to the ball as it grows, which made rolling around very satisfying. Bumping into an obstacle knocks an item loose, which adds a nice bit of challenge. Finally, the UI clearly shows how much time is left, so I always knew how long I had. 
No bugs were found during my playtest.

#### Report 2
Game Developer: Hai Hu
Instead of the default cat, the player is a brand-new custom character, which immediately gives the game its own personality. The animations are a highlight. The idle, walking, jumping, and kicking states all switch naturally based on movement, and the jump and kick animations in particular are super smooth and cute. The level is uniquely decorated and built around climbing upward, with a ground, platforms at different heights, and several different items to find, so exploring feels natural and comfortable. Moving with A/D or the arrow keys and jumping with W or UP felt responsive, and there's no double jumping. Kicking an item with SPACE sends it flying in the direction of the kick. The UI checklist ticks items off as you kick them, and a clear timer shows how much time is left.
No bugs were found during my playtest.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)

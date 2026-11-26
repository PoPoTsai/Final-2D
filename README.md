# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
One of the biggest issues I had was with the public void Kick method in the Kickable script, as I knew I needed to do a _rigidbody.AddForce() in order to get the objects to get kicked, but
I couldn't figure out how to get the correct movement and direction of the object. At first I tried setting within the AddForce parameters a simple "force" variable from the method "Kick"s
parameters and then "Force2D.Impulse" for how the force was applied, but this would cause the object to only jump upwards, which was not at all what I wanted. So then I tried multiplying the
force by different values, going bigger and bigger, but that only caused the object to increase in height. I alternatively, even tried multiplying by my own vector with "new Vector (1, 1, 0)",
which had worked to some degree, but was only able to apply the force in one direction, which isn't what I had wanted, nor was it possible with how limited my given parameters were. I thought
about moving the method entirely to the "Player" script which had direction, but knew I would likely get points deducted for it. So I sat down and thought for a while before randomly looking
at my leftKick and rightKick gameObjects that had the "KickAttack" script in them, and realized how much of a massive idiot I was. Since I was able actively change the Kick Amount Vector3 in
both of them, I could set my leftKick to a negative value X, and positive Y, and a positive X and Y for my rightKick with was much multiplication I needed for how far I could send each object.
This solved the issue of direction and strength, so I simply went back to my first draft of using only "force" and "Force2D.Impulse" as paramaters for AddForce(), and... it still didn't work.
At this point I was incredibly frustrated, until I realized my kickable objects had their "freeze X position" constraint enabled, which was embarassing, and I quickly turned that off and finally was able to apply a correct amount of force onto the objects I kicked.

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
To Nathaniel:
- From the first draft the game seemed mostly okay to me
- While playing, the character would freeze every now and then while playing so you may need to see what is affecting it
- Some of the kick animations were at a weird delay, and also wouldn't occur when midair
- The objects were able to be kicked fine, though the kicked amount felt weak, so maybe increase it
- I liked the map you made
- The character movement seemed fine to me

#### Report 2
To Quint:
- The game you sent me already seemed mostly complete with little to no errors
- The movement felt clean, the map was fine, and the animations all worked well
- My only comment would be the jump height, to maybe increase it slightly so platforming is easier
- All around, the game seems mostly ready to submit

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
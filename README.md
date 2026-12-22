# Knock back

Something is inside the egg. Knock, and it knocks back.

A 3D browser toy where rhythm becomes anatomy. After three exchanges the egg hatches, and the creature is built from what you played:

- each knock in your first rhythm grows a leg, and longer pauses make longer legs
- each knock in your second grows an eye, and its pauses set the eye sizes
- each knock in your third grows a horn, and its speed sets the length of the fur
- its name is your first rhythm in syllables

Then stroke it, poke it, or tap a beat on the floor for it to copy. Send its egg to a friend and their knocks finish the next creature.

## How it works

One HTML file with no build step. Raw WebGL2, with no 3D library, models, textures or audio files. The shell is a spherical Voronoi diagram split into rigid shards, the fur is up to 17,000 strands, the crack light on the floor comes from the same diagram, and all sound is synthesised with Web Audio. The only outside request is a Google Font.

Open `index.html` in a current browser to run it.

Made with [Claude Code](https://claude.com/claude-code).

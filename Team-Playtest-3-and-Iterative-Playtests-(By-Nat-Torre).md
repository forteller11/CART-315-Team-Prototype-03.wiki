# Team Playtest 3

WebGL Build: https://mortebouse.itch.io/chanatsol-prot-3

### DESIGN QUESTION + MAIN IDEA:
“How would people feel about a game where you need to perform most of the actions using the same button?”

For this prototype, different mechanics from each of our prototypes (jumping, propelling, grabbing(using an arm/arms)) would be accessible via the same button – the space bar in this case – only at different times during play. The player would also need to play around and learn which actions are possible via a bit of trial and error. Given that these three mechanics didn’t involve the “combination” mechanic from my prototype, we ended up implementing combinations a different way. The modes are programmed to overlap occasionally, but with a lot of restrictions.

Based on feedback from my previous prototype, I tried to do the following:

* More eyecatching UI (Animated UI, less UI, UI that spawns closer to the player’s focal point)
* Same size UI, but a bigger player. Still, avoid making them too big.
* Different modes that all do something, instead of only looking like they do something
* More intuitive button input
* Give better clues to how the player’s input is affecting the outcome of the gameplay, without flooding them with too much text

### SURVEY:
* How hard was it to understand how the game worked/what you could do? Did you have enough clues given to you?
* How intuitive did it feel to have to use the space bar to perform most functions? Did it feel needlessly inhibiting?
* Does the UI do enough to keep your attention and provide you with information? How effectively did you absorb its content?
* Did you try to push and throw blocks around a lot to see what would happen?
* How is it, aesthetically? Most importantly, do the animations look nice? Do they look awkward at all?
* Any special comments you’d like to make about your experience playing the game?

### NOTES FROM PLAYTESTING:
* Some stuff caused significant confusion for the players (namely the mode text and flame). The flame was meant to be a decoration/clue that the room on the right of the level was important, but a few people thought you had to interact with it. Admittedly, it is more distracting than we initially planned to it be, probably because it sticks out more than everything else. The mode text was there to indicate the scope of the player’s actions at any given time but it ended up distracting rather than clarifying anything.
* It seems like most weren’t against the idea of having the space bar the action button, but some weren’t into how limited they were by it. A couple people seemed to feel as though half of their inputs weren’t registered, which is a definite problem.
* It seems most people were able to figure out what to do using the clues + a bit of trial and error, and that the text and its contents were nice and visible for the most part. It seems like my attempts to implement more effective UI seem to have for the most part succeeded, then.
* Basically everyone said that the player sprite clashed with the rest of the aesthetic, but that the rest of the aesthetic went together. I didn’t draw it all of course, but I asked because when combining elements from separate spritesheets there is always a chance that some things would look out of place. Not as many people commented on the animations but one person said that the parallax scrolling and sprite changes looked good, and the positive feedback we got on the UI suggests that the animations for the text were good as well.
* Generally, the feedback was positive, which is a good sign. I wished that I could have seen their reactions in person so I could have determined better how this prototype fared in comparison to the previous one, though.

### TEAM DISCUSSION:
* We decided that this was another strong contender for the prototype that we would iterate upon. We decided on improving this one over prototype 2 (the other strong contender) in the end because we had a much clearer idea of how we would improve upon it.
* Given the recommendation that new mechanics should only be added in iterative prototype 1, we decided to focus exclusively on adding gameplay for our first round of iterations, and then only fix the problems relating to art for the second round. Besides, doing art takes longer and some of us were very busy the week we would work on iterative prototype 1.
* Given that some people didn’t like that we didn’t let them jump while holding the blocks, we discussed whether it would be better to map the jump to a different button. We decided not to do this ultimately because we thought the way we had it already was more unique, since as a lot of games let you jump and throw things at once. Plus, we liked our gimmick of only being able to use one button for actions other than walking, and changing this would mean giving up on that. 

# Iterative Playtest 1:

**WebGL Build:** https://mortebouse.itch.io/team-chanatsol-iterative-prot-1

### DESIGN QUESTIONS + MAIN IDEA:
“How do we come up with a level that takes advantage of the way our game mechanics were programmed in?”

“Would people feel better about our single-button gimmick if we were to fix its bugginess and apply it in a puzzle-solving context?”

This is an iteration on prototype 3. We mainly focused on creating an actual level with a beginning and end, as well as addressing a few frustrations and confusing aspects of the gameplay.

Based on feedback from the previous prototype, we tried to do the following: 
* Fix the bug where people couldn’t jump while on top of grabbable objects
* Give the player more of a challenge and objective, since our previous version was mainly just a tech demo
* Remove elements that were confusing the player, such as the fire decoration and the mode text

### SURVEY: 
* What’s your opinion of the level design? Do you feel like things were set up in such a way that you could figure out how to exit the dungeon in a manner that was challenging yet not too frustrating?
* When it came to opening the door in the dungeon’s ceiling, would you say the clue hidden in the parallax background helped you figure out which object you needed to throw over to the other side of the room?
* Do you feel like the level’s puzzle took full advantage of the game’s mechanics? Why/Why not?
* Is the level too long? Too short?
* What’s your opinion on the size of the level?
* Do you notice anything that seems like a bug? Did these inhibit your experience? 
* Any special comments you’d like to make about your experience playing the game?

### NOTES FROM PLAYTESTING: 
* There are many, many signs that the level design was unclear. So many that I’m gonna write them as a list:
  * There was a lack of clear indication in the environment of what you needed to interact with and how, as well as a lack of effective feedback indicating that the player’s actions achieved something. This was such a problem that most people did not figure out how to escape. This means that this aspect needs to be re-evaulated completely.
  * One person thought that because the player faced right at the start, they needed to break through the wall on the right, and spent a long time trying to do that.
  * The parallax clue went unnoticed by most, if not all of the playtesters.
  * Some did not even notice that there was a dungeon door at all, so this really needs to be indicated more clearly

* The grabbing (and hurling, to a certain extent) was hard to achieve for some because of a lack of indication over when they’ve successfully grabbed. People tended to struggle and fall off because they weren’t able to accurately control when they jumped and when they grabbed. There also still seems to be a few people who hate the fact that the grab and jump are mapped to the same button at all, since they had the tendency to fall off while attempting to throw the block.
* People seemed alright with the size of the level, as there were no major complaints in that department
* Some seemed to think that the level took advantage of the mechanics, while others seemed lukewarm about it or didn't answer the question asked about it at all.
* And then there are the bugs, or at least the stuff that came off as bugs to people. I’m also gonna write these as a list:
  * At the end, a boundary collision issue lets people wander off into the abyss. Related to this, there were a few texture glitches
  * You get softocked if you or if all of the objects you need fall off the level and the lack of a restart makes this a definite problem for some of the testers. Also, if they all fall off the platforms this happens as well, since the limitations of the controls prevent the items from ever returning to the upper levels.
  * Some felt that the camera followed the player too slowly, especially when they are performing a jump, and that it was possibly too high.
  * After a jump is performed you can’t run immediately, according to one person.
  * One person said the jumping was sticky

### TEAM DISCUSSION:
* Considering the amount of problems our game has at the moment, we likely wouldn’t be able to complete it without doing a lot more work. Not a bad thing, except that we wouldn’t be just fixing minor bugs, like we were suggested to be doing at this point. We would have probably have to do more than just one more iterative prototype in order to take care of all of the problems in it at the right pace. The next step would absolutely be to focus on fixing the level design problems so that the puzzle is easier to complete, followed by bug fixing and then finally making graphical enhancements to tie the aesthetic together.
* We considered changing the implementation of the throwing so that the player hurls the object up in the air instead. This would be to try and address the problems that come with preventing the player from jumping and holding at the same time without having to map the jump to a different button. This would, however, not be a minor change to make and therefore we would have to test people’s reactions to it in a similar manner to the way we did in our first version of team prototype 3.
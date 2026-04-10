## Gameplay & Player Experience

-   are they playing the way you envision they would play the game?
-   people were playing slower than devs, cause they haven't played it
    at all, makes sense
-   my voice line keeps playing.... stop that... make it less common...
-   Jump feels real stubby, maybe just up here? (crows nest gear
    collection)
-   Enemy can keep getting hit - infinite score - we want to keep it in
    but infinite score :(
-   Are enemies dying randomly? getting death bark but he's not doing
    anything to combat them - pushing over the edge? they take a bit
    because they have the same kill floor
-   Swinging enemy killed the brute with a bomb after xavier already
    died

## Bugs & Technical Issues

-   Y'all are doing full key remapping? it's broken.
-   Xavier didn't get his checkpoint - should be for everything but
    restarting game bug is still there
-   Something with the restart is bugging things out, entering cannon
    animation isn't working after restart
-   Enemies still have a collider after dying - already noted bug
-   Also are we keeping the green debug line
-   felt the sting of the no checkpoint but he knows it's a bug

## Visuals, Art & Audio

-   fully exploring everything but not realizing what the light beams
    were - making their way around, some with more success than others
-   majority of people started out with cannon and missed the first
    couple of times, then have to learn how to fight enemies - got
    better every time, big learning curve, definitely learning but not
    quite that fast
-   playtesters might not have seen the intro cinematic and maybe that's
    why they were lost on what to do? If they saw it, we could assume
    they would go toward the big shiny light
-   didn't know what the big shiny light was - could be because it's
    static?
-   Start platform...what's the deal with it - will be making it into a
    player ship
-   Cannon textures - reads as very reflective - is it made out of iron,
    both anchor and cannon look like they're wet
-   Spatial audio for enemies is weird - feels like they're closer than
    they actually are
-   Likes the heal sound feedback
-   Art is looking great and polished
-   Big untextured destructible wall - what are they supposed to be....
    oops i forgot to think about that
-   Could throw the temp wall texture on it, but need to be able to
    differentiate it - could do the classic big crack in the wall -
    Dewey said sounds like a good solution, worth trying - X marks the
    spot, big red X
-   Sputtering sound? things constantly landing on the ground?
-   Feels like a cohesive experience, start to finish has a flow
-   could make the bomb pieces different colors? the spotlights are
    working because he knows what's there, maybe new users aren't having
    the same experience
-   Hard to say if light beams + cinematic is enough since he knows what
    to do, but new players might read the beams as search lights? you
    can add iconography to them, bomb fragment icon hovering over them
    in space?
-   something to make them look more directional or UI like - big and
    glowing but can be many things since there's no texture or
    movement - blurring the line between diegetic and ui, gets read as
    diegetic element
-   2 ways you can take signposting - nondiegetic waypoint marker on the
    HUD (destiny diamond, breadcrumb trail) or in universe (go to the
    red ship to get this bomb part, make the ship very obviously red to
    convey to the player)
-   from working on characters - a lot of color for 3d assets in games
    is not typically getting color straight from diffuse color - can
    make many varieties of things from a grayscale - different colors to
    help break up visuals
-   Gray question: was having trouble on UV unwraps on rounder objects,
    seams obvious - never as bad as you think it's going to be, players
    are rarely stopping especially in our type of game, depends on
    object, you have to make a cut somewhere - was working on railing
    pillar - anywhere there's a hard edge or saucer like, can be a cut
    around the outside and cut the left and right side of it since they
    won't face the player, or cut one side and lay it out like a
    rectangle, some texture stretching is fine, it's gonna happen,
    you're gonna get away with a lot more than you think you can
    especially with an object like that, you're gonna look at it more as
    a big picture, as few seams as possible
-   Alexis question: lighting pass, new skybox, lots of lamps - how was
    that in terms of atmosphere
   -   no qualms about the lighting, could read things well enough, no
       legibility issues!!!
   -   people were saying it's too dark, transitioned back into dusk,
       helped with upping visibility
   -   we didn't have anyone say they couldn't see!
   -   Didn't think this is any darker than it has been before, but xavier
       didn't really have problems with the darkness anyway
   -   How are you guys feeling about the state of the lighting now?
   -   Lighting for a dark scene can give you easier contrast, some games
       do blue tinted but not actually dark values, some games are very
       dark but contrasts that with intentional bright places
   -   peer reviews were saying it's still dark but tristan gameplay video
       was old lighting, then they said they liked the new lighting
-   Definitely feeling more vibrant overall, might just be because
    there's more textures and new cool skymap

## UI / UX & Feedback

-   Likes the feedback on collecting health pickup
-   Likes the reworked cannon controls UI
-   swinging enemy feedback is nice (i think death animation?)
-   "just trust the green indicator" - xavier
-   No indicator of telling him of when to leave the vault - will play
    voice line and change objective earlier - could put glow on the door
-   Sly cooper 2 or 3 - waypoint marker that looks similar to what we're
    going for that exists in the world, but more like an arrow or google
    map pin, with icon on it
-   Make the waypoint more obviously an indicator

## Level Design & Navigation

-   Likes that the intro cinematic doesn't repeat on a reset, works well
    for pacing
-   how did play testing go?
-   several people had trouble with figuring out where to go and what to
    do
-   3 weeks left: gotta be selective about what changes we're going to
    make and what the biggest goal is with what we wanna accomplish from
    here to the end, no new systems, locking everything into place
-   Dewey was wondering what an anchor is doing on a sky ship, answered
    his own question, he's headCANNONing that a sky ship needs an anchor
    to not float away
-   Xavier got tricked by not interactable ladders
-   Dewey got to planting the bomb and fighting locked in enemies, then
    died, no checkpoint after vault - "that's tough, I would give up at
    that point" - Dewey
-   Lot of ships in the middle that are either being overshot or
    undershooting, going over middle ships but undershooting large
    ships - having a hard time judging distance
-   Couldn't tell if he was supposed to go to middle ships or jump over
    them - feels like he's doing something wrong by skipping the ships
    but also they don't have a bomb piece
-   Are the ships falling? Yes but very slowly
-   Checkpoints - die and falling off ship should both work
-   was frustrated after dying after vault and having to replay, Dewey
    said this is a vertical slice, so prioritize people getting through
    the game rather than going through the loop a bunch of times
-   -   likes the clouds, gorgeous vibes, very sea of thieves??

## Performance

-   could tell some people play FPS games normally, could tell some
    people were new to it, different every time
-   frame rate dip in vault, really jarring - "went from buttery smooth
    to 14 fps" - looking into that specifically this week
-   Vault is not having the experience we're hoping, frame rate,
    consider not having that to smooth things out, but it's late in the
    process - just reading as frame rate is going down considerably
   -   Xavier was having stuttering and lag, might be because of
        lighting but might not be

## Misc / Team Notes

-   dewey, xavier, no aaron, no evan
-   xavier said tristan has a cool shirt
-   MOHAMMED THUMBS UP
-   OH graphics settings! nobody worked on this game
-   LOVES the new intro cutscene
-   Sword idle looks like a wooden stick
-   Likes seeing the character, likes being able to exit the cannon
-   xavier didn't order his food.... he's in trouble.....
-   MOHAMMED IS ON THE MOVE #vlog
-   checkpoint was trippy - falling and then suddenly on the crows nest
-   Respawn fade out and fade in - so that you know it's a reset,
    catching him off guard, score change? but too subtle
-   Cannons are holding angle that you finished aiming at, camera
    tilting - neat affect but is messing with the alignment on the
    animation
-   dpi? api? changed idk
-   getting catapulted off enemies
-   Dewey is getting so fast
-   cool death animation
-   "I want to get through the whole thing" - Dewey
-   What are you guys thinking about the projectile? should it stay red?
    I think yes.... Xavier said it's important that they stand out and
    the red is doing that
-   "wow. jerks" - Xavier to swinging enemies throwing bombs at him
-   Xavier said he's having a disproportionately hard time with the
    cannons, most of his deaths are from that
-   Swinging enemies just kill themselves - getting hit by each other's
    bombs
-   Swinging enemies feel like the largest threat in the game by a large
    margin because they can snipe you from pretty far, pistol bullets
    are slow, can dodge but that's also fun
-   DEWEY DID IT - 125,400 score - banner 105,400 and score screen are
    showing diff things
-   switching tabs is just lowering opacity instead of actually
    switching
-   Numbers are still placeholders
-   You death conditioned... "words to live by"
-   "am i old now.... "- Dewey
-   materials and tile maps - do they have control over diffuse color
    within unreal? or is it all directly from the diffuse map? what does
    the shader set up look like? there is a node system, can multiply
    whatever's needed
-   Xavier had his mic muted he was freaking out
-   "we weren't getting any callouts, minus 2s in chat" - Dewey
-   couldn't find the cannon
-   slow boiled frogs....???
-   we had no questions... Dewey said that we all know everything....
    xavier believes it!
-   Xavier "I will beat the game... someday...."
-   "I see others succeed and it makes me try harder"
-   he made a pun with the skybooter name....
-   Bungie talk!!!!!! 23rd - talking about Bungie, introducing
    themselves, invited Mitch the other MSU grad, he's busy fighting
    community fires, they like to focus mostly on QA

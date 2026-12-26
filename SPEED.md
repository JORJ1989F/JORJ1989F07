# What was done to make these games load faster

Produced by Jack Orville Rose Jr

Every page in this repo was loaded and timed. The slow ones were profiled, and the slowest start-up steps were rewritten. The numbered lists below say what was changed in each one. Levels, rules, sounds and pictures are meant to be the same as before.

**On a Windows PC with Intel graphics.** The first visit is mostly spent building shaders, and the table below does not show that, because it was timed without a graphics card. Measured on a Windows PC with Intel UHD 630 graphics: twenty ordinary shaders took about 10 seconds one after another and 4.7 seconds started together. The texture painters that were split up went from 9 to 2.4 seconds (Kitefur), from 7.8 to 1.2 seconds (Duskbell, Quiltwake, Tidelost) and from over 60 seconds to about 1 second for ten materials (Seamrippers). These are shader timings, not whole page loads. After the first visit Chrome keeps the finished shaders.

**How it was timed.** The original page and the patched page were opened one after the other in Chrome with an empty profile, over a stand-in for GitHub Pages held to 100 Mbit a second and 30 ms, on a slow two-core computer with no graphics card. "Ready" is when the first screen is up and answers. Each figure is one visit, and two visits to the same page can differ by a tenth, so a small change either way means nothing. That computer cannot show what is gained from more processor cores or from a graphics driver that builds shaders side by side.

**Later visits.** What a game has downloaded is kept on the computer, so it starts without asking the site for each file again, and it also starts without a connection. A new publish clears it.

**If you build a game again** from its source folder, run `node speed/repatch.mjs ../JORJ1989F07/games/the-game` from the JORJ1989F10 repo afterwards. It puts the three.js patches back.

| Game | Ready before | Ready now | Changes |
|---|---:|---:|---:|
| Backing Track Video Studio | 0.7 s | 1.2 s | 6 |
| Chalk Band — animated instruments from MIDI and Guitar Pro | 1.1 s | 0.8 s | 5 |
| ChalkTab | 7.1 s | 6.4 s | 3 |
| Chord Chart Studio | 0.6 s | 0.4 s | 5 |
| Chord Chart Studios | 0.1 s | 0.2 s | 3 |
| Dab and the Colourless Book Remastered | 2.2 s | 1.1 s | 6 |
| First Loaf | 9.4 s | 8.0 s | 14 |
| Four Islands Flying Club | 5.2 s | 4.1 s | 11 |
| Frankenstein's Monster | 4.9 s | 4.3 s | 12 |
| Frizz and the Nine Sunshards | 3.8 s | 3.3 s | 15 |
| Frostbite Frenzy | 0.8 s | 0.8 s | 7 |
| Get Stuff Done! | 6.2 s | 1.6 s | 6 |
| Glasshouse Bloom | 4.0 s | 3.8 s | 12 |
| Glazewick | 1.5 s | 0.7 s | 6 |
| ISO 9001 Audit Kit | 0.2 s | 0.2 s | 2 |
| Larkpost | 3.7 s | 3.3 s | 14 |
| Paint 3D | 0.3 s | 0.3 s | 9 |
| Patch and the Broken Moon | 3.5 s | 3.1 s | 15 |
| Play-Along Studio | 0.7 s | 0.5 s | 4 |
| Play-Along Studio 2 | 0.8 s | 0.4 s | 6 |
| Plush Bedlam '99 | 5.0 s | 5.7 s | 14 |
| Plush Valley Remastered | 1.5 s | 1.3 s | 10 |
| Ridge Runner Nine | 2.0 s | 1.5 s | 10 |
| Seamrippers | 5.0 s | 4.3 s | 14 |
| String Shapes | 0.3 s | 0.2 s | 3 |
| The Listening Dark | 0.2 s | 0.3 s | 4 |
| Web Site Studio | 0.2 s | 0.2 s | 2 |
| Wick and the Long Dusk | 1.7 s | 1.9 s | 9 |
| Workbench War | 6.1 s | 5.7 s | 14 |
| Zuzu and the Wind-Up Isles | 1.2 s | 1.2 s | 12 |

## Backing Track Video Studio
`games/backing-tracks/`

1. 14 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. 19 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
3. 3 typeface files are fetched with the page, so words do not appear late.
4. Its libraries were shipped with every comment and space. They are now squeezed, which saves 6 KB of download.
5. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
6. Pointing at Play in the library starts its downloads before you click.

## Chalk Band — animated instruments from MIDI and Guitar Pro
`games/chalk-band/`

1. 20 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. 5 typeface files are fetched with the page, so words do not appear late.
3. Its libraries were shipped with every comment and space. They are now squeezed, which saves 5 KB of download.
4. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
5. Pointing at Play in the library starts its downloads before you click.

## ChalkTab
`games/chalktab/`

1. 2 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
3. Pointing at Play in the library starts its downloads before you click.

## Chord Chart Studio
`games/chord-charts/`

1. 5 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
3. 5 typeface files are fetched with the page, so words do not appear late.
4. Its libraries were shipped with every comment and space. They are now squeezed, which saves 216 KB of download.
5. Pointing at Play in the library starts its downloads before you click.

## Chord Chart Studios
`games/chord-chart-studios/`

1. 2 typeface files are fetched with the page, so words do not appear late.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Pointing at Play in the library starts its downloads before you click.

## Dab and the Colourless Book Remastered
`games/dab-4k/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
3. 15 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
4. 2 typeface files are fetched with the page, so words do not appear late.
5. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
6. Pointing at Play in the library starts its downloads before you click.

## First Loaf
`games/first-loaf/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shaders are built once, for the picture the game draws into. They used to be built a second time for a screen format that was never used.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 35 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
8. 3 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
9. 67 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
10. 2 typeface files are fetched with the page, so words do not appear late.
11. Its libraries were shipped with every comment and space. They are now squeezed, which saves 22 KB of download.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Four Islands Flying Club
`games/four-islands-flying-club/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 20 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
7. 3 typeface files are fetched with the page, so words do not appear late.
8. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Frankenstein's Monster
`games/frankensteins-monster/`

1. Stone and plaster relief: each column’s noise steps are worked out once and shared by every row, instead of again for every point (same picture).
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
5. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
6. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
7. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
8. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
9. 4 typeface files are fetched with the page, so words do not appear late.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

## Frizz and the Nine Sunshards
`games/frizz/`

1. Cloth and paint pictures look their random numbers up in small tables instead of mixing them again four times for every sample (same pictures).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
8. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
9. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
10. 39 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
11. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
12. 4 typeface files are fetched with the page, so words do not appear late.
13. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
14. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
15. Pointing at Play in the library starts its downloads before you click.

## Frostbite Frenzy
`games/frostbite-frenzy/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Laptops with two graphics chips are asked for the faster one.
5. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
6. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
7. Pointing at Play in the library starts its downloads before you click.

## Get Stuff Done!
`games/gsd/`

1. 121 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. 6 typeface files are fetched with the page, so words do not appear late.
3. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
4. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
5. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
6. Pointing at Play in the library starts its downloads before you click.

## Glasshouse Bloom
`games/glasshouse-bloom/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 37 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 43 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 3 typeface files are fetched with the page, so words do not appear late.
9. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

## Glazewick
`games/glazewick/`

1. 16 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
2. 3 typeface files are fetched with the page, so words do not appear late.
3. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
4. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
5. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
6. Pointing at Play in the library starts its downloads before you click.

## ISO 9001 Audit Kit
`games/iso-9001/`

1. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
2. Pointing at Play in the library starts its downloads before you click.

## Larkpost
`games/larkpost/`

1. The 3D fur noise is worked out with plain numbers instead of making a dozen short lists for each of its 110,592 points (same noise).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 39 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
8. 5 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
9. 5 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
10. 2 typeface files are fetched with the page, so words do not appear late.
11. Its libraries were shipped with every comment and space. They are now squeezed, which saves 18 KB of download.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Paint 3D
`games/paint-3d/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 15 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
7. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
8. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
9. Pointing at Play in the library starts its downloads before you click.

## Patch and the Broken Moon
`games/patch/`

1. Cloth and paint pictures look their random numbers up in small tables instead of mixing them again four times for every sample (same pictures).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
8. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
9. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
10. 46 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
11. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
12. 2 typeface files are fetched with the page, so words do not appear late.
13. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
14. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
15. Pointing at Play in the library starts its downloads before you click.

## Play-Along Studio
`games/play-along/`

1. 7 typeface files are fetched with the page, so words do not appear late.
2. Its libraries were shipped with every comment and space. They are now squeezed, which saves 215 KB of download.
3. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
4. Pointing at Play in the library starts its downloads before you click.

## Play-Along Studio 2
`games/play-along-2/`

1. 14 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. 26 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
3. 106 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
4. 3 typeface files are fetched with the page, so words do not appear late.
5. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
6. Pointing at Play in the library starts its downloads before you click.

## Plush Bedlam '99
`games/plush-bedlam-99/`

1. The start-up code waits for all of the game’s own scripts, so a fast download can no longer run it too early.
2. The three helper threads that sculpt people now always have work waiting. The crowd is sculpted three people ahead while the page paints the one before, instead of one at a time.
3. The brawlers and the referee of the first match are sculpted while the crowd is being made, so they are ready when their turn comes.
4. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
5. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
6. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
7. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
8. Laptops with two graphics chips are asked for the faster one.
9. 7 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
10. 28 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
11. 4 typeface files are fetched with the page, so words do not appear late.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Plush Valley Remastered
`games/plush-valley-4k/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 20 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
7. 5 typeface files are fetched with the page, so words do not appear late.
8. Its libraries were shipped with every comment and space. They are now squeezed, which saves 15 KB of download.
9. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
10. Pointing at Play in the library starts its downloads before you click.

## Ridge Runner Nine
`games/ridge-runner-nine/`

1. The rock, snow, soil and metal surfaces are painted from noise by the processor. The noise and the cell pattern now use faster arithmetic with the same answers.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Laptops with two graphics chips are asked for the faster one.
6. 4 typeface files are fetched with the page, so words do not appear late.
7. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
8. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
9. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
10. Pointing at Play in the library starts its downloads before you click.

## Seamrippers
`games/seamrippers/`

1. Plush bodies are worked out only near the cloth: empty air and solid stuffing are skipped four steps at a time (same shape).
2. The shader that paints the textures was one giant program for all materials; it is now one small program per material, all built side by side (same picture).
3. Bumps are painted in one short loop instead of three to five written-out copies of the whole material, so Windows builds the shader several times faster (same picture).
4. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
5. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
6. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
7. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
8. Laptops with two graphics chips are asked for the faster one.
9. 31 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
10. 3 typeface files are fetched with the page, so words do not appear late.
11. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## String Shapes
`games/string-shapes/`

1. 3 typeface files are fetched with the page, so words do not appear late.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Pointing at Play in the library starts its downloads before you click.

## The Listening Dark
`games/listening-dark/`

1. 2 typeface files are fetched with the page, so words do not appear late.
2. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
3. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
4. Pointing at Play in the library starts its downloads before you click.

## Web Site Studio
`games/web-site-studio/`

1. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
2. Pointing at Play in the library starts its downloads before you click.

## Wick and the Long Dusk
`games/wick/`

1. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
2. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
3. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
4. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
5. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
6. 3 typeface files are fetched with the page, so words do not appear late.
7. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
8. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
9. Pointing at Play in the library starts its downloads before you click.

## Workbench War
`games/workbench-war/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shaders are built once, for the picture the game draws into. They used to be built a second time for a screen format that was never used.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
8. 38 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 2 typeface files are fetched with the page, so words do not appear late.
10. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. 1 PNG picture is packed tighter with not one pixel changed, which saves 31 KB.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Zuzu and the Wind-Up Isles
`games/zuzu/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
9. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

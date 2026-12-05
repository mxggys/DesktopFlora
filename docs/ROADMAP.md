# Roadmap

Wishes noted for later, in the order they came.

## Look and feel: from good to real

Go through every kind one at a time and make it look as real as it can, so it feels like it is really raining or
snowing on the screen. Rain first.

- Depth: a far layer (small, faint, slow, a little blurred), a middle one, and a rare near one (big, blurred, fast).
- Light from the wallpaper: what falls takes the colour and brightness of what is behind it.
- Motion blur as a camera sees it: thin, faint streaks rather than drops.
- Unevenness: showers coming and going, gusts, pauses.
- The glass as a lens: drops that bend and mirror what is behind them.
- Less is more: rather fainter and sparser than a full screen.
- Better shaders throughout.

Kinds to go through: snow, autumn leaves, rain, cherry blossoms, thunderstorm, fog, hail, sleet, freezing rain.

## Next round: on "Go", in this order

Rule throughout: perfect what is there rather than add more; keep memory and processor use low. Measure memory and
CPU before and after each step, and leave nothing in that costs much for what it shows.

1. Take out for good: all sound (thunder included), the weather widget, the wallpapers. Rainbows and frost flowers
   stay out.
2. Leaves that really flutter down and land, turning and rocking; more leaf shapes (maple, oak, birch).
3. Better rain and snow shaders: more depth, softer blur near and far.
4. Snow: softer drift shapes, flakes that break up a little as they land, wind blowing snow off the edges.
5. Rain: truer splashes, drops gathering and running together along window edges.
6. Thunderstorm: lightning that branches truer, clouds lighting up for a moment.
7. Fog: denser near the ground, thinner higher up, drifting slowly.
8. Hail and graupel: bounce off the taskbar more, hail lies a moment and melts.
9. Cherry blossom: petals turn more softly, a few stay lying on windows.
10. Transitions: when the weather outside changes, blend still more gently.
11. Memory: measure, shrink buffers; aim well under 60 MB.
12. Idle: next to no processor use while nothing falls.
13. Games and full screen: detect them more reliably and then pause entirely.
14. Settings: tidier, fewer switches, clear groups.
15. Christmas mode: a snowman in the drift, fairy lights along the top of the screen.

Not wanted: rainbows, sound, wallpapers, the widget, frost flowers, a stress-test round, a live-preview rework,
a "new in this version" note.

## Slimming down (decided Nov 2026)

DesktopFlora should only show the weather outside on the Windows screen, and show it beautifully. Fewer extras,
better looks.

Out (done in 0.35.0):
- Autumn storm, blossom wind, graupel. Leaves mixed with rain still stick wet to the glass now and then.
- Misted glass.
- The moon, for now; it may come back later, done better.
- Christmas (fairy lights, snowman).

- Halloween, all of it: ghosts, pumpkins, signs, the candlelit cursor (0.36.0).

Stays, made better (next, when the go comes):
- The cozy glow.
- Puddles and splashes on the taskbar.
- Wet window edges and hanging drops.
- Wet leaves stuck to the glass.
- Snow blown off heaps and window edges.
- The lightning flash.
- Light taken from the wallpaper.

Stays as is:
- The other weathers, the weather controls, drops drying on the glass, and every behaviour setting.

Open:
- What to do for Christmas instead, if anything; to be decided together.

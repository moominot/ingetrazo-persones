# People for IngeTrazo

**Website of the extensions:** <https://moominot.github.io/extensions-ingetrazo/>

Light 3D people (0.6 to 1.6 MB each, under 9,000 triangles) to give scale and life to architectural drawings: forty-three standing, walking, sitting, crouching and lying, with children running and playing and people dancing; four pairs (hand in hand, a handshake, a mother and her son, a man walking his dog); and twenty-seven animals: two dogs, standing and walking, and the farm and other animals of Rocketbox (cows, a bull, a pig, goats, a sheep, horses, a donkey, camels, a roe deer, hens, a rooster, ducks, geese and a sparrow). The **Library** extension of IngeTrazo can list them and fetch each one when it is used.

![The people](preview.jpg)

- `people/` – one `.glb` each, in metres, feet on the ground, already posed (no skeleton).
- `walk/` – the people who walk or run, again, with a skeleton and their walking cycle (it steps in place). Render Studio moves them in a video.
- `thumbs/` – a picture of each.
- `index.json` – the list: names (English, and the 20 other languages of IngeTrazo; automatic translations, not reviewed by native speakers), categories, size and checksum, the avatar and animation each comes from, and for a walking person its walking version (size, checksum, and the cycle: frames, frames per second, stride and speed).

## Where they come from

All are made from the [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox), © 2020 Microsoft, under the [MIT licence](LICENSE.md). You may use them, also in commercial work, and share them as long as you keep that notice.

Changes made here: one still pose (or, in `walk/`, the walking cycle kept in place), from the library's own animations or made by hand, smaller textures, and hair shading and tone adjusted.

This is an unofficial collection. It is not made or endorsed by Microsoft.

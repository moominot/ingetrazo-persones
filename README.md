# People for IngeTrazo

**Website of the extensions:** <https://moominot.github.io/extensions-ingetrazo/>

Light 3D people (0.6 to 1.6 MB each, under 9,000 triangles) to give scale and life to architectural drawings: forty-three standing, walking, sitting, crouching and lying, with children running and playing and people dancing; four pairs (hand in hand, a handshake, a mother and her son, a man walking his dog); and twenty-seven animals: two dogs, standing and walking, and the farm and other animals of Rocketbox (cows, a bull, a pig, goats, a sheep, horses, a donkey, camels, a roe deer, hens, a rooster, ducks, geese and a sparrow). The **Library** extension of IngeTrazo can list them and fetch each one when it is used.

![The people](preview.jpg)

- `people/` – one `.glb` each, in metres, feet on the ground, already posed (no skeleton).
- `walk/` – the people who walk or run, again, with a skeleton and their walking cycle (it steps in place). Render Studio moves them in a video.
- `flat/` – sixty flat people that always face the camera, one `.igz` (an IngeTrazo component) each, in ten drawing styles from 1620 to 2015. See [their credits](FLAT-CREDITS.md).
- `thumbs/` – a picture of each.
- `index.json` – the list: names (English, and the 20 other languages of IngeTrazo; automatic translations, not reviewed by native speakers), categories, size and checksum, the avatar and animation each comes from, and for a walking person its walking version (size, checksum, and the cycle: frames, frames per second, stride and speed). The flat people are in a list of their own, `flat`, with their style, years, height in metres and source.

## Flat people

![The flat people](preview-flat.jpg)

They need the version of the Library that comes after 0.10.0, or open any `.igz` in IngeTrazo. Three things to know: with the sun from the side their shadow is only a line; in a video they turn with the camera; and they do not walk.

## Where they come from

The 3D people and animals are made from the [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox), © 2020 Microsoft, under the [MIT licence](LICENSE.md). You may use them, also in commercial work, and share them as long as you keep that notice.

Changes made here: one still pose (or, in `walk/`, the walking cycle kept in place), from the library's own animations or made by hand, smaller textures, and hair shading and tone adjusted.

The flat people of the four oldest styles are cut out of prints of the Rijksmuseum, in the public domain; those of the other six are drawn by code from the 3D people above, under the same MIT licence. [Each one's source](FLAT-CREDITS.md).

This is an unofficial collection. It is not made or endorsed by Microsoft or the Rijksmuseum.

The water behind a boat, and the water when something goes into it.

![A boat at speed](img/boat.webp)

## What you'll see

- **A wake behind every boat:** a bow wave pushed up at the front, a trough behind, and the
  **V of chevrons** every boat draws, opening at the same angle whatever the speed and bending where
  the boat turns. White foam lines, a churn of bubbles behind the stern, bubbles thrown off the bow
  that fall back and pop, and spray, more the faster you go. It grows as the boat picks up speed and
  dies away as it drifts.
- **A wake behind swimmers:** a player wading or an animal crossing the surface leaves a smaller V
  with a churn behind. Nothing under water: a diver's wake fades where they went under.
- **A splash** where anything falls into water: a ring that spreads and fades, droplets and bubbles,
  sized by what fell and how fast. An apple is light, an ingot dense, a block heavy, a player heavier.
  A heavy splash leaves foam on its ring.

![Round a turn](img/turn.webp)

![From above](img/from-above.webp)

![Behind a swimmer](img/swimmer.webp)

![A splash](img/splash.webp)

## Good to know

- It's **client only**: your game draws every wake you can see, and the server needs nothing.
- It works with shaders (Complementary included).
- In first person your own wake fades out near your eyes, so a swim doesn't fill your view.
- Settings are in `config/beautifulwake-client.toml`: turn off the sheet, the lines, the foam, the
  spray, splashes or swimmers' wakes, or make the whole wake bigger with `wake.scale`.

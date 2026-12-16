# Gully Bird

A little flappy-style game for the GTA VI phone on a jailbroken PS5. Tap Cross (×) to flap through the gaps between the towers. Stay out of the water!

## Install

1. Install the latest FruitBasket.
2. Open Get Apps in FruitBasket and install Gully Bird.

For an offline install, send install-gullybird.elf from Releases to port 9021 on your PS5 once.

## Build

Needs the PS5 payload SDK and Python 3 with NumPy and Pillow.

The installer is in release/install-gullybird.elf.

The sounds need FFmpeg to build. On the console they need FruitBasket 0.2.8 or later.

CI builds pushes, pull requests and tags with the FruitBasket submodule as pinned. Every Monday, and when you start it by hand, it also builds against the latest FruitBasket release and says which version and commit it used. Those builds are never released. A tag won't release if the pinned FruitBasket is older than its latest release. Update the submodule to that release, then tag again.

GPL-3.0

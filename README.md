# Safe Crystals (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Safe Crystals in the game](./docs/cover.webp)
<!-- /pictures -->

Holding an end crystal, you cannot punch the obsidian or bedrock under your aim by mistake.
For Minecraft `26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client only: it
works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [mrkoszos/nocrystalbreak](https://github.com/mrkoszos/nocrystalbreak) (commit `11fa868`, MIT).
> It is not made by, endorsed by, or affiliated with the upstream author or Mojang Studios. It
> was written new in Blood after the behaviour of the upstream mod.

Some servers may see client aids in fights as unfair. Check the rules of the server.

## Use

- With an end crystal in your main hand, your attack on obsidian or bedrock does nothing.
  Placing the crystal and hitting crystals or players works as always.
- `B` turns the protection on and off, with a line in the action bar.

| Option | Default | What |
|---|---|---|
| Enable mod | on | The protection |
| Show actionbar messages | on | A line when the key switches it |

## Better than the original

- **Bedrock too.** Crystals stand on obsidian and on bedrock. The original guards obsidian only.
- **Needs no other mod.** The original needs Fabric API and Cloth Config.

## Install

In the Marrow launcher, or `marrow add safecrystals`.

## Status

Its in-game test, [`tests/e2e/safecrystals.json`](./tests/e2e/safecrystals.json), passes in the real Minecraft 26.4.1.

Tested with the Marrow test host and a short fuzz run. The game test covers punching obsidian and bedrock with a crystal in hand, a held attack sliding onto obsidian, placing a crystal and the toggle key. Until Marrow v0.3.20 the held case is stopped by blocking both attack and use; pressing use lifts it.

## License

Port code: MIT ([`LICENSE`](./LICENSE)). Upstream: MIT
([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).

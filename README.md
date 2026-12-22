> **This is my fork of [coder/balatrobot](https://github.com/coder/balatrobot)**, a Balatro mod that serves a JSON-RPC API so that programs can play the real game. The project is the work of its [upstream authors](https://github.com/coder/balatrobot/graphs/contributors), and this fork's `main` has no code changes of mine. I use the fork for fixes I need when bots play the real game. My reinforcement learning work is in [balatro-rl](https://github.com/garfield-oo7/balatro-rl).

### My work on this fork

None of this is merged upstream. It is based on v1.5.2.

- **[`fix/cash-out-stale-total`](https://github.com/garfield-oo7/balatrobot/tree/fix/cash-out-stale-total)**: from the second round of a run, an immediate `cash_out` could pay the previous round's total. The endpoints now wait for the current round's cash-out button. Includes a test over two rounds.
- **[`local/luna-pass2`](https://github.com/garfield-oo7/balatrobot/tree/local/luna-pass2)**: the combined branch. On top of the fix above, it includes:
    - replies that arrive after a client has timed out are dropped, so they no longer answer the next request;
    - selling Invisible Joker no longer waits 30 seconds, and selling a joker under Verdant Leaf returns the updated state;
    - the game state reports whether the current boss is disabled;
    - Celestial packs that open on Black Hole no longer hang. This applies [upstream's own fix](https://github.com/coder/balatrobot/commit/d14210e) from `dev` to v1.5.2.

### Pull requests I closed

- [#245](https://github.com/coder/balatrobot/pull/245) added a `reroll_boss` endpoint. I closed it as a duplicate because upstream's `dev` branch already had one.
- [#246](https://github.com/coder/balatrobot/pull/246) pinned the Ruff version in CI. I closed it myself the same day.

I also reproduced the Black Hole hang on a real run and confirmed upstream's fix in [#199](https://github.com/coder/balatrobot/issues/199).

The upstream README follows unchanged.

---

<div align="center">
  <h1>BalatroBot</h1>
  <p align="center">
    <a href="https://github.com/coder/balatrobot/releases">
      <img alt="GitHub release" src="https://img.shields.io/github/v/release/coder/balatrobot?include_prereleases&sort=semver&style=for-the-badge&logo=github"/>
    </a>
    <a href="https://discord.gg/TPn6FYgGPv">
      <img alt="Discord" src="https://img.shields.io/badge/discord-server?style=for-the-badge&logo=discord&logoColor=%23FFFFFF&color=%235865F2"/>
    </a>
  </p>
  <div><img src="./docs/assets/balatrobot.svg" alt="balatrobot" width="170" height="170"></div>
  <p><em>API for developing Balatro bots</em></p>
</div>

---

BalatroBot is a mod for Balatro that serves a JSON-RPC 2.0 HTTP API, exposing game state and controls for external program interaction. The API provides endpoints for complete game control, including card selection, shop transactions, blind selection, and state management. External clients connect via HTTP POST to execute game actions programmatically.

## 📚 Documentation

https://coder.github.io/balatrobot/

## 🚀 Related Projects

- [**BalatroBot**](https://github.com/coder/balatrobot): API for developing Balatro bots
- [**BalatroLLM**](https://github.com/coder/balatrollm): Play Balatro with LLMs
- [**BalatroBench**](https://github.com/coder/balatrobench): Benchmark LLMs playing Balatro

## 🙏 Acknowledgments

This project is a fork of the original [balatrobot](https://github.com/besteon/balatrobot) repository. We would like to acknowledge and thank the original contributors who laid the foundation for this framework:

- [@phughesion](https://github.com/phughesion)
- [@besteon](https://github.com/besteon)
- [@giewev](https://github.com/giewev)

The original repository provided the initial API and botting framework that this project has evolved from. We appreciate their work in creating the foundation for Balatro bot development.

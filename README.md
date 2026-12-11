<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c5cfc,100:f472b6&height=180&section=header&text=Muse-PvP&fontSize=42&fontColor=ffffff&animation=fadeIn" alt="Muse-PvP banner" />
# Muse-PvP

![Muse-PvP](assets/hero.svg)
> Muse PVP is a relay-themed, turn-based PvP-style arena prototype. The included browser demo is a local, no-login practice loop against an AI opponent. The Python modules describe the modular game architecture for future live rooms.
![Muse AI](https://img.shields.io/badge/Muse%20AI-7c5cfc?style=for-the-badge)
![museai](https://img.shields.io/badge/museai-7c5cfc?style=flat-square)
![FedPromptly](https://img.shields.io/badge/FedPromptly-fedpromptly.com-ff7a59?style=flat-square)
</div>
## Screenshots

![muse-pvp-cozy-mascot](assets/muse-pvp-cozy-mascot.png)

![muse-pvp-glitch](assets/muse-pvp-glitch.png)


---

![MuseAiBot header](docs/header.png)

# Muse PVP

<img width="2560" height="1440" alt="muse-pvp-glitch" src="https://github.com/user-attachments/assets/44c5da35-d4ff-4b5a-ae47-37ab65f03d30" />

Muse PVP is a relay-themed, turn-based PvP-style arena prototype. The included browser demo is a local, no-login practice loop against an AI opponent. The Python modules describe the modular game architecture for future live rooms.

## Run the browser demo

Open `lobby/index.html` directly in a browser, or serve the repository with any static file server:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/lobby/index.html
```

## Gameplay

1. Browse the local relay lobby or enter Practice Mode.
2. Pick a character with a distinct combat passive.
3. Choose Attack, Guard, or Charge before the timer expires.
4. Read the relay log and adapt when a glitch changes the rules.
5. Win to earn EXP and rematch from the results screen.

## Tree

- `ai/trainer.py` — practice-battle AI decision logic.
- `characters/` — character format and example loadouts.
- `game/` — deterministic battle rules, timer, glitches, and EXP.
- `lobby/index.html` — self-contained browser client and local lobby.
- `moves/` — approved move definitions and community submissions.
- `relay/` — room management and protocol notes.
- `client/` — platform packaging notes.
- `audio/` — reserved music and SFX locations.

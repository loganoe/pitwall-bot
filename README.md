# Pitwall racing bot

A neural-network driver for [Pitwall](https://github.com/siddharthahiremath/pitwall), Siddhartha Hiremath's
F1-style racing game in which every car is driven by a Python script.

[`bot.py`](bot.py) is our current bot, **Bitter 3.3 (Glenmarra build)**. It is one self-contained file: one script
drives both cars, it needs only NumPy, and it fits under the game's 200,000-character upload limit.

## Run it

1. Start a local Pitwall server, or log in to a hosted race. The
   [game's README](https://github.com/siddharthahiremath/pitwall#readme) explains both.
2. Open **My script**, choose **Upload .py**, and pick `bot.py`.

The network weights and part of the code are stored compressed inside the file, which is why it looks like a block
of random characters. Upload it as it is.

## How it works

A small neural network does the driving, and ordinary code around it handles the jobs where rules work better.

| Part | What it does |
|---|---|
| Driver network | A small transformer (about 170,000 parameters) that reads the car, the road ahead and nearby cars, then chooses steering, throttle, brake and DRS. |
| Battery model | A second learned head that decides when to use and when to recharge the battery. |
| Strategy | Chooses pit stops and tyres from tyre wear and the weather forecast, and stops the two cars from getting in each other's way in the pits. |
| Traffic | Predicts where nearby cars are heading and steers around stopped ones. |
| Recovery | A tiny separate network that gets the car going again after a spin. |

Everything runs in plain NumPy and takes about a millisecond per decision.

## How to train your own

This is the outline of the method. The training code and simulator are not part of this repository, so you write
these pieces yourself. You need the [game engine](https://github.com/siddharthahiremath/pitwall), Python, NumPy,
PyTorch and ideally a recent GPU.

1. **Build a fast simulator.** Reinforcement learning needs a huge amount of driving. Rewrite the engine's physics
   (grip, tyre wear, battery, DRS, walls and car contact) to step thousands of cars at once as PyTorch tensors.
   Compare it step by step with the real engine until they agree.
2. **Make many tracks.** Use the engine's track generator, and keep some tracks aside that are never trained on.
3. **Decide what the driver sees and does.** It sees its own car, the shape of the road ahead and the cars nearby.
   It picks steering, throttle or brake, battery use and DRS, each from a fixed set of levels.
4. **Choose a small network.** It has to run in plain NumPy and fit in the upload. A small transformer works.
5. **Train with PPO.** Run many races at once. Reward progress around the track, and penalise damage, contact and
   leaving the road. Race the driver against copies of itself and against other drivers, including bad ones.
6. **Add the other parts.** Write pit strategy and safety rules as ordinary code. Train small separate models for
   jobs such as battery use, predicting other cars and recovering from spins.
7. **Pack it into one file.** Store the weights as 8-bit integers, compress them, and include a NumPy copy of the
   network. Check that it gives the same outputs as the PyTorch one.
8. **Test in the real engine.** The simulator is only a copy. Run full-length races from both grid positions
   against your previous version, and replace it only if the new one does better.

## History

All from December 2026. The four racer bots are in [`bots/`](bots) and upload the same way as `bot.py`. They are
kept as they were, so they are weaker than the current bot.

| Version | What changed |
|---|---|
| Hand-written bots | Where we started, built on sid's public "rocket" bot. |
| [racer-1](bots/racer1.py) | Our first neural-network driver, trained with reinforcement learning. Older than the track-limits rule, so it picks up penalties. |
| [racer-2](bots/racer2.py) | Better around slow and erratic cars. |
| [racer-3](bots/racer3.py) | Better tyre management and qualifying. |
| [racer-4](bots/racer4.py) | A new transformer network and a fuller race-strategy layer. |
| Bitter | A new driver trained through self-play. |
| Bitter 2 | Better teamwork in the pits and prediction of other cars. |
| Bitter 3 | Learned battery use and improved tyre strategy. |
| Bitter 3.1 | Extra traffic handling. |
| Bitter 3.2 | Steers around stopped cars. |
| Bitter 3.3 | Learned spin recovery. |
| Bitter 3.3, Glenmarra build | Race-day tuning. **This is `bot.py`.** |

## Credits

The game, its physics and its rules are by [Siddhartha Hiremath](https://github.com/siddharthahiremath/pitwall).

## Licence

[MIT](LICENSE). You are free to use, modify and share these bots, including in your own entry. You must keep the
copyright notice that credits Logan Vimalaraj: the comment at the top of each bot file and the `LICENSE` file.

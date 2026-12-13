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

## How it was trained

1. **A fast copy of the game.** The game's physics were rebuilt to run on a GPU, so thousands of cars can practise
   at once, and checked against the real engine.
2. **Reinforcement learning.** The driver learned with PPO, on many generated tracks, by racing against copies of
   itself and against other drivers.
3. **Separate smaller models.** Battery use, traffic prediction and spin recovery were each trained on their own.
4. **Packing.** The weights are shrunk to low precision so that everything fits in one upload.
5. **Testing.** A new version raced older ones in the real engine before being used.

The training code and simulator are not part of this repository.

## History

All from December 2026. Only the current bot is included here.

| Version | What changed |
|---|---|
| Hand-written bots | Where we started, built on sid's public "rocket" bot. |
| racer-1 | Our first neural-network driver, trained with reinforcement learning. |
| racer-2 | Better around slow and erratic cars. |
| racer-3 | Better tyre management and qualifying. |
| racer-4 | A new transformer network and a fuller race-strategy layer. |
| Bitter | A new driver trained through self-play. |
| Bitter 2 | Better teamwork in the pits and prediction of other cars. |
| Bitter 3 | Learned battery use and improved tyre strategy. |
| Bitter 3.1 | Extra traffic handling. |
| Bitter 3.2 | Steers around stopped cars. |
| Bitter 3.3 | Learned spin recovery. |
| Bitter 3.3, Glenmarra build | Race-day tuning. **This is `bot.py`.** |

## Credits

The game, its physics and its rules are by [Siddhartha Hiremath](https://github.com/siddharthahiremath/pitwall).

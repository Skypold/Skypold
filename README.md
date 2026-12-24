# Paul-Émile Ducatel

Industrial engineer (EILCO), consultant. I build open, data-driven tools around **Formula 1 race strategy and performance**, as a path towards a strategy or performance engineering role in F1.

Every project separates what is **measured** (official timing through [FastF1](https://github.com/theOehrly/Fast-F1)), what comes from the **regulations**, and what is **assumed**. None of it uses team data.

## Race strategy

| Project | What it does | Try it |
|---|---|---|
| [**Pit Wall Strategy**](https://github.com/Skypold/pit-wall-strategy) | Race strategy simulator calibrated on every 2026 race: tyre wear, fuel, pit loss, SC/VSC Monte Carlo, undercut duels. **±0.33 s per lap** mean error. | [live](https://skypold.github.io/pit-wall-strategy/) |
| [**Race Engineer**](https://github.com/Skypold/f1-race-engineer) | Replay of 113 sessions of 2026 on the track map, pit-stop analysis, strategy rewrite from any lap, rule-based analyst, transcribed team radio. | [live](https://skypold.github.io/f1-race-engineer/) |
| [**Prediction from free practice**](https://github.com/Skypold/f1-prediction-essais-libres) | Predicts qualifying and race order from FP1–FP3 and measures accuracy GP by GP (qualifying: 2.07 positions vs 2.30 for the baseline). In French. | [live](https://skypold.github.io/f1-prediction-essais-libres/) |

## Car performance

| Project | What it does | Try it |
|---|---|---|
| [**Twin Garage**](https://github.com/Skypold/f1-twin-garage) | 3D garage on top of an F1 2026 digital twin (QSS lap solver, 1.2 % blind error on lap time): change a part, see the lap time on 22 circuits. | [live](https://skypold.github.io/f1-twin-garage/) |
| [**Braking Lab**](https://github.com/Skypold/f1-braking-lab) | Compares two drivers' braking corner by corner in every 2026 qualifying session, with GPS-aligned telemetry. | [live](https://skypold.github.io/f1-braking-lab/dashboard/) |
| [**Ride Height vs Plank Wear**](https://github.com/Skypold/f1-ride-height-plank) | Ground effect, front/rear ride height and plank wear on real 2026 laps: how low can the car run before disqualification risk? | [live](https://skypold.github.io/f1-ride-height-plank/dashboard/) |
| [**PU Thermal Efficiency**](https://github.com/Skypold/f1-pu-thermal-efficiency) | What one point of ICE thermal efficiency is worth in power and lap time, 2014–2025 vs 2026 rules. | [live](https://skypold.github.io/f1-pu-thermal-efficiency/dashboard/) |

## Sim racing

| Project | What it does | Download |
|---|---|---|
| [**Le Muret**](https://github.com/Skypold/le-muret-releases) | Formerly Pit Wall Télémétrie. Telemetry app for Assetto Corsa EVO, F1 25 and Forza Horizon 6, plus a race strategy pit wall for F1 Manager 2024: session debrief with goals set for your level, corner-by-corner analysis, voice coach, setup sharing, drift scoring, F1 Manager car setup finder. In French and English. | [LeMuret.exe](https://github.com/Skypold/le-muret-releases/releases/latest) |

## Tools

Python (pandas, NumPy, FastF1), plain HTML and JavaScript (single-file apps, no build), Three.js.

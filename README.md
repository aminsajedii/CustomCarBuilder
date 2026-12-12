# Custom Car Builder

Build a car your way, then find out whether it is actually fast.

Choose an engine, gearbox, chassis and the rest of the hardware, dress it in a body design, and race the result against well-known real cars. Everything is calculated in your browser.

**Live site:** https://aminsajedii.github.io/CustomCarBuilder/

## What you can do

### Build
- 72 engines and electric motors, 72 gearboxes, 36 chassis
- 17 brake systems, 18 tyres, plus suspension, drivetrain, aero, wheels, battery, fuel and tuning stages
- Any engine can be tried with any compatible gearbox. The site tells you whether the pairing is a factory one, needs an adapter, is over the gearbox's torque rating or cannot work
- 45 body designs with their own dimensions and drag figures, in 8 paint colours

### Look
- Side, front and rear drawings in a hand-sketched style
- A 3D model you can turn
- An X-ray view showing where the engine, gearbox or battery sits

### Race
- Drag strip over a quarter mile or one kilometre
- Braking test, including brake fade over repeated stops
- Laps of 8 real circuits
- Dry, damp or wet surface, with air temperature and altitude
- Up to 4 opponents, chosen from 39 real cars or your own saved builds

### Share
- Name your car and sign it as its builder
- Send a challenge link: your friend sees your car in the lane next to theirs
- Export a build sheet as PNG or PDF
- Save builds in your garage (kept in your browser only)

## How the simulation works

The model uses each engine's torque curve, the real gear ratios, rotating inertia, clutch or torque-converter launch, weight transfer, aerodynamic drag and downforce, tyre grip, brake heat and fade, and a computed racing line for lap times.

## How accurate is it?

Average difference from published figures for the 39 reference cars:

| Figure | Difference |
|---|---|
| Quarter mile (402 m) | about 2.5% |
| Top speed | about 2–3% |
| 100–0 km/h braking | about 4% |
| 0–200 km/h | about 7% |
| 0–100 km/h | about 9% |

The model was tuned against these same cars, so expect larger errors for unusual combinations. Lap times, fuel use and custom builds have not been checked against real measurements. Much of the part data has not been verified against primary sources.

## Running it

The whole site is one file, `index.html`. Open it in a browser or host it on any static server. No account, database or build step is needed. Web fonts load from Google Fonts; without a connection the page falls back to system fonts.

## Credits and notices

- Circuit centre lines: [TUMFTM racetrack-database](https://github.com/TUMFTM/racetrack-database), licensed LGPL-3.0.
- Car and component names belong to their owners and are used only to identify and compare them. This project is not affiliated with or endorsed by any manufacturer.
- The car drawings are original approximations, not manufacturer artwork or technical drawings.
- All performance figures are simulated. Do not use them for real vehicle modification or safety decisions.

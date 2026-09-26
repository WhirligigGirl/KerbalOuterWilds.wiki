
<img width="540" height="540" alt="Signalscope_3BrittleHollow_v2" src="https://github.com/user-attachments/assets/146afb1b-17df-4a78-b3a7-6e6467ebcc4f" />

Brittle Hollow is the slightly larger co-hatchling of Timber Hearth, and the nearest planet to us. Its surface looks something like a cracking egg, which gives the planet its name. It has a substantially lower density than Timber Hearth, implying that it is made of just rock with very little iron, or perhaps that it is in fact hollow on the inside.

[Note from Feldspar: Isn't the Attlerock the nearest planet to us?]

[Note from Chert (Property of Chert!): Moons aren't planets.]

[Note from Hornfels: Moons are indeed planets.]

[Note from Gossan: Oh no, not this again.]

| Data Type | Data | 
| ----------- | ------- |
| Adjectival Form | Hallowian |
| Apsides | Apohollow / Perihollow |
| Abbreviation | BH |
| **ORBITAL ELEMENTS** | |
| Reference Body | The Sun |
| Semimajor Axis | 1.36 au |
| Orbital Period | 624.8 days (1.59 years) |
| Eccentricity | 0.006 |
| Inclination | 2.1° |
| Long. of Asc. Node | 0° |
| Argument of Periapsis | 0° |
| Mean Anomaly at Epoch | 55° |
| **PHYSICAL PROPERTIES** | |
| Radius | 1.2 Rₜₕ |
| Surface Gravity | 0.8333 *g* |
| Density | 4.063 g/cm³ |
| Mass | 1.2 Mₜₕ |
| Rotation Period | 51,290s (14h 14m 50s) |
| Circular Velocity | 7.6 km/s |
| Escape Velocity | 10.8 km/s |
| Atmosphere | stellar occultation studies suggest Hearth-like atmosphere. |

| **OBSERVATIONAL PROPERTIES** | Nearest | Average | Furthest |
| ---------------------------- | ------- | ------- | -------- |
| Apparent Magnitude           | -2.48   | 0.40    | 1.60     |
| Angular Diameter             | 60.56"  | 14.96"  | 8.52"    | 



## Kerbal Wilds Spoilers

Brittle Hollow is the only planet in this mod primarily made of procedurally generated terrain. After the very detailed Ember Twin map, I thought I'd 'take it easy' for Brittle Hollow. That uh. Did not happen. BH uses layers of PQSMod_VertexVoronoi to generate its terrain, and that particular PQSMod\* is quite buggy. It turns out that the order of operations matters quite a lot for getting VertexVoronoi to behave. It can not be placed after other PQSMods, because on its own it does not update terrain normals, leading to weird rendering issues. But it also can't be placed too early, or else other mods will deform the 'zero altitude' kill sphere somehow. This took at least as long to troubleshoot as it would have to make a hand-made map, but a hand-made map would not have had the extremely high frequency detail made possible by VertexVoronoi (the nearly vertical cliff faces with sharp edges in particular would be impossible with a hand painted heightmap), so I kept at it until it worked.

<img alt="screenshot168" src="https://github.com/user-attachments/assets/918753d6-d91a-471f-86f6-96b29e7d6b52" />

Brittle Hollow's terrain is almost a fractal of increasingly smaller and smaller voronoi cells overlaid atop one another. This is relatively easy to land on, since it's close to level everywhere except the nearly vertical cliff faces between cells. as long as you're not coming down right over a cliff edge, you're unlikely to tip over.

It would be interesting to imagine a rover capable of exploring this planet. If you design such a vehicle, please send screenshots! The rover would either have to land at a high spot and be capable of safely descending (and only ever go downhill), or it must be able to scale cliffs! Even the smallest level of voronoi cells are too steep to be traversed with a traditional rover.


\*PQSMod: PQS stands for Procedural Quad Sphere--the terrain system KSP uses for rendering planets up close. A PQSMod is a modifier for that sphere, such as a heightmap, color map, or procedural noise.

Optional: Higher resolution photo.

**Scale-Specific Values in Absolute Units**
| Data Type | RSS Scale | Quarter Scale | KSP Scale | Toy Scale |
| --------- | --------- | ------------- | --------- | --------- |
| Radius (m) | 7,200,000 | 1,800,000 | 720,000 | 60,000 |
| Mass (kg) | 6.36×10²⁴ | 3.973×10²³ | 6.36×10²² | 4.41×10²⁰ |
| Density | 4.063 g/cm³ | 16.252 g/cm³ | 40.63 g/cm³ | 487.56 g/cm³ |
| Semimajor Axis (m) | 198,637,085,000 | 49,659,271,300 | 19,863,708,500 | 413,827,260 |
| Semimajor Axis (au) | 1.328 | 
| Orbital Period (s) | 53,984,147 | 26,992,074 | 17,071,286 | 616,007 |
| Orbital Period (YDh) | 1y 259d 20h | 312d 10h | 197d 14h | 7d 3h |
| Rotation Period (s) | 51,289.7 | 25,644.9 | 16,219.2 | 4,682.1 |
| Rotation Period (hms) | 14h 14m 50s | 7h 7m 25s | 4h 30m 19s | 1h 18m 2s |
| Atmosphere Height | 112,000 | 98,000 | 70,835 | 12,320 |

**Atmospheric Properties**
| Data Type | Value |
| --------- | ----- |
| Pressure (atm) | 0.628 |
| Height (RSS) | 112,000 |
| Temperature | 252 |
| Adiabatic Index | 1.39 |
| Molar Mass | 29.43 g/mol |
| **COMPOSITION** | |
| Nitrogen | 89% |
| Carbon Dioxide | 8% |
| Ammonia | 2.3% |
| Neon | 0.7% |
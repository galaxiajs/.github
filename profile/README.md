# Galaxia

Galaxia is a star system you build, run and fly through in the browser. You set the clock to any date, and the system is drawn at its real sizes, at its real distances and in its real light.

It began in 2016 as a school project. The 2021 version is [still online](https://galaxia-js.web.app), with its [source](https://github.com/Ernxst/Galaxia). The next version is being built now, and the rest of this page is about it.

## Why a real system is hard to draw

Almost every picture of a planetary system is drawn so that there is something to look at. The planets are many times too big, the gaps between them are squeezed, and the night sides are lit.

![Two strips from the Sun to Neptune. In the upper one the planets are enlarged and evenly spaced. In the lower one every body is at its real size and distance, and none is wide enough to see.](https://raw.githubusercontent.com/galaxiajs/.github/main/profile/scale.svg)

At its real scale the solar system is nearly empty. Fit the line from the Sun to Neptune across a 4K screen and the Sun is a little over one pixel wide, Jupiter is an eighth of a pixel and Earth is a hundredth. The lower strip above has all nine bodies drawn in white at their true sizes, and none of them shows.

It is also mostly dark. Sunlight thins with the square of the distance, so a camera set for a sunny day on Earth sees almost nothing from Jupiter outward, and is blinded at Mercury.

![Eight identical balls, each in the sunlight at one planet, at an exposure set for Earth. Mercury and Venus are white, Earth is light grey, Mars is mid grey, and Jupiter to Neptune are almost black.](https://raw.githubusercontent.com/galaxiajs/.github/main/profile/light.svg)

Galaxia draws both as they are. Nothing is made bigger or moved closer, and the only thing that changes with the light is the camera's exposure, as it would for a real camera. That leaves the hard part: making a system that is nearly empty and mostly dark easy to find your way round, to read and to enjoy.

## How it works

**Positions come from the clock.** Every orbit is an equation of time, so any date is worked out directly, with nothing to step through on the way. Jumping a century costs the same as waiting a second, and time runs backwards as easily as forwards. Orbits turn slowly, as real ones do. Bodies do not pull on each other, so nothing collides or is thrown out.

**Bodies are worked out, not modelled.** A planet is a sphere solved for each pixel it covers, with no mesh of triangles and no rays to trace. Its edge is exact however close the camera is, and the whole system is drawn in one pass.

**Light is in physical units.** A star gives off its real amount of light at its real temperature, every other body reflects its measured share of it, and the camera has an exposure. A system can have any number of stars.

**Every number has a source.** The solar system's orbits come from the tables NASA's Jet Propulsion Laboratory publishes, and its planets' brightness from Mallama, Krobusek and Pavlov (2017). TRAPPIST-1 follows Agol et al. (2021), Alpha Centauri follows Akeson et al. (2021) and Kepler-16 follows Doyle et al. (2011). Where something has never been measured, such as which way a planet's orbit faces, the stand-in is written down next to the numbers.

**The system is yours.** Those four are examples. The renderer is built for systems of up to 50,000 stars, planets and moons that you put together yourself, and assumes nothing from the solar system.

## Where it stands

The new renderer runs. These were measured in December 2026 on an M1 MacBook, in Chrome, at 1792 × 1120:

| Scene | GPU time for one frame |
|---|---|
| The solar system: the Sun, 8 planets and 22 moons | 0.19 ms |
| A generated system of 50,000 bodies | 0.25 ms |
| A grid of a million bodies, as a stress test | 7.7 ms |

A 60 Hz screen allows 16.7 ms. The renderer has only been timed against Galaxia's own earlier ones, not against anyone else's.

Most of what makes a world look like a world is still missing:

| Part | State |
|---|---|
| Orbits at any date, forwards or backwards | Built |
| Light in physical units, from any number of stars | Built |
| The way a bare surface reflects sunlight | Built |
| The solar system, TRAPPIST-1, Alpha Centauri and Kepler-16 from published measurements | Built |
| Generated systems of up to 50,000 bodies | Built |
| Bodies smaller than a pixel | Wrong: they blink, and come out too dark or too bright |
| Close views of the smallest moons | Not steady yet |
| Surface maps | Not started |
| Atmospheres | Designed, not built |
| Rings and eclipses | Not built, though earlier versions had them |
| Building and editing a system on screen | Not built: for now a system is chosen in the page's address |
| The interface | Not designed |

## Ten years

| Year | Version |
|---|---|
| 2016 | A school project. |
| 2018 | Universe Simulator, a desktop program in Python. |
| 2021 | The first web version, in Vue and three.js: [online](https://galaxia-js.web.app), [source](https://github.com/Ernxst/Galaxia). It is the only version released so far. |
| 2022 to 2024 | A second web version, started again from nothing. Its [front page](https://galaxiajs.space) is still up. |
| 2025 | Skies and atmospheres on their own. |
| 2026 | Three WebGPU renderers, one after another. The first built each body from pieces of mesh on the GPU, the second found each sphere by casting a ray for every pixel, and the third solves each sphere exactly and casts no rays. |

Each of the 2026 renderers was faster than the one before it and drew less of a world. The third is the first to be built by carrying the previous one's light and orbits forward and being timed against it, and it is the one described above.

The current work is private until there is something to show.

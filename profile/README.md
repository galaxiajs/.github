# Galaxia

An interactive journey through space and time, in the browser. You build a star system, you hold the clock, and you see it as it would really look.

## Real sizes, distances and light

Most space apps cheat so that you can see something: planets drawn many times too big, distances squeezed, night sides lit. Galaxia doesn't.

- **A real system is almost empty.** Seen whole, its worlds cover well under one percent of the screen, and most are smaller than a pixel.
- **Light is real.** A night side is black, and a moon of Saturn gets about a ninetieth of the sunlight our Moon does.
- **Scale is real.** Sizes and distances run across many orders of magnitude in one scene.

How a person finds, reads and feels a system that is honestly drawn is the problem Galaxia exists to solve.

## What makes it possible

- **Every moment at once.** Each position is worked out from the clock alone, with nothing simulated in between. Pausing, reversing or jumping centuries costs the same as standing still.
- **The system is yours.** The solar system is one scene among many. Galaxia is built for systems of up to 50,000 bodies, with any number of stars, edited while they run.
- **Numbers with sources.** Every figure is measured, derived or given by you.
- **One camera.** It goes from any distance down to a body's surface.

## Ten years

Galaxia began in 2016 as a school project. It became a Python desktop simulator in 2018 and a web app in 2021, which is [still live](https://galaxia-js.web.app) with [its source](https://github.com/Ernxst/Galaxia). The renderer has been rebuilt several times since, three of them in 2026. The experience it aims for has not changed: no cuts, silence, and scale felt as time.

## Where it stands

The current work is a new WebGPU renderer. It is fast because it knows its scene, which a general renderer cannot: every body is a sphere, and every position is a function of time. Today it draws stars, planets and moons in physically correct light. Surface maps, rings, atmospheres and eclipses are not built yet.

That work is private until it is ready to show.

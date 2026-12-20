<div align="center">

# Smallpaint

**A global illumination path tracer in ~250 lines of C++ - and perhaps the most beautiful bug ever.**

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-b84a39.svg)](LICENSE) &nbsp; [![Hand-coded: 2010](https://img.shields.io/badge/Hand--coded-2010-4c566a.svg)](#hand-coded-in-2010---intentionally-frozen) &nbsp; [![Status: Intentionally Frozen](https://img.shields.io/badge/Status-Intentionally%20Frozen-555555.svg)](#hand-coded-in-2010---intentionally-frozen)

<a href="https://twominutepapers.github.io/smallpaint/">
  <img src="docs/assets/hero_compare.webp" alt="Smallpaint painterly Halton bug compared with fixed Monte Carlo path tracer" width="640">
</a>

[**Try the Interactive Mouse-Over Split**](https://twominutepapers.github.io/smallpaint/) &nbsp;&middot;&nbsp; [**Watch the Code Walkthrough Lecture**](#watch-the-code-walkthrough--full-rendering-course) &nbsp;&middot;&nbsp; [**Full Rendering Course (Website)**](https://users.cg.tuwien.ac.at/zsolnai/gfx/rendering-course/) &nbsp;&middot;&nbsp; [**Original Smallpaint Page**](https://users.cg.tuwien.ac.at/zsolnai/gfx/smallpaint/)

<sub>Left: original painterly bug (<a href="smallpaint_painterly.cpp"><code>smallpaint_painterly.cpp</code></a>) &nbsp;&middot;&nbsp; Right: fixed Monte Carlo path tracer (<a href="smallpaint_fixed.cpp"><code>smallpaint_fixed.cpp</code></a>)</sub>

</div>

---

## Perhaps the Most Beautiful Bug Ever

**Smallpaint** is a small educational renderer I hand-coded in 2010 to implement the classic Monte Carlo path tracing global illumination algorithm in roughly **250 effective lines of C++** - soft shadows, antialiasing, reflections, refractions, color bleeding, and caustics.

Looking at the painterly side of the image above, you probably won't see what you would expect from a ray tracer: it has an interesting look that resembles an oil painting. **Please meet smallpaint.**

### What's causing this?

The cause of the painterly look is actually a bug - perhaps the most beautiful bug I have ever written:

1. **Correlated Halton dimensions** - both low-discrepancy Halton sequences are initialized identically in base 2 at `(0, 2)` ([`smallpaint_painterly.cpp#L244-L247`](smallpaint_painterly.cpp#L244-L247)) and stepped in lockstep on every diffuse bounce ([`#L174-L175`](smallpaint_painterly.cpp#L174-L175)).
2. **A messed-up hemisphere sampler** - outgoing diffuse directions are formed directly as `N + hemisphere(...)` ([`smallpaint_painterly.cpp#L148-L154`](smallpaint_painterly.cpp#L148-L154), [`#L173-L183`](smallpaint_painterly.cpp#L173-L183)) without rotating the sample into an orthonormal basis around the surface normal - and without even normalizing `ray.d`. Compare the proper orthonormal basis and independent sampling fix in [`smallpaint_fixed.cpp#L235-L249`](smallpaint_fixed.cpp#L235-L249).

Hence, it is called *smallpaint*. One would wish that every bug could look just as beautiful as this one.

---

## TU Wien Student Submissions

Starting from those same ~250 lines of C++, students in our Rendering course at TU Wien modified the geometry, materials, sampling, and light transport to create these renders. Click any image to view it at full resolution.

<p align="center">
  <a href="docs/assets/students/bernhard_rainer.jpg" title="Bernhard Rainer"><img src="docs/assets/thumbs/bernhard_rainer.webp" alt="Bernhard Rainer" width="23.5%"></a>
  <a href="docs/assets/students/christian_koessler.webp" title="Christian Kössler"><img src="docs/assets/thumbs/christian_koessler.webp" alt="Christian Kössler" width="23.5%"></a>
  <a href="docs/assets/students/stefan_doppelbauer.webp" title="Stefan Doppelbauer"><img src="docs/assets/thumbs/stefan_doppelbauer.webp" alt="Stefan Doppelbauer" width="23.5%"></a>
  <a href="docs/assets/students/michael_probst.webp" title="Michael Probst"><img src="docs/assets/thumbs/michael_probst.webp" alt="Michael Probst" width="23.5%"></a>
  <br>
  <a href="docs/assets/students/florian_spechtenhauser.webp" title="Florian Spechtenhauser"><img src="docs/assets/thumbs/florian_spechtenhauser.webp" alt="Florian Spechtenhauser" width="18.6%"></a>
  <a href="docs/assets/students/jean_baptiste_kaiser.webp" title="Jean-Baptiste Kaiser"><img src="docs/assets/thumbs/jean_baptiste_kaiser.webp" alt="Jean-Baptiste Kaiser" width="18.6%"></a>
  <a href="docs/assets/students/michael_kammer.webp" title="Michael Kammer"><img src="docs/assets/thumbs/michael_kammer.webp" alt="Michael Kammer" width="18.6%"></a>
  <a href="docs/assets/students/michael_rebec.webp" title="Michael Rebec"><img src="docs/assets/thumbs/michael_rebec.webp" alt="Michael Rebec" width="18.6%"></a>
  <a href="docs/assets/students/silvana_podaras.webp" title="Silvana Podaras"><img src="docs/assets/thumbs/silvana_podaras.webp" alt="Silvana Podaras" width="18.6%"></a>
  <br>
  <a href="docs/assets/students/bernhard_langer.webp" title="Bernhard Langer"><img src="docs/assets/thumbs/bernhard_langer.webp" alt="Bernhard Langer" width="23.5%"></a>
  <a href="docs/assets/students/manuel_kroeter.webp" title="Manuel Kröter"><img src="docs/assets/thumbs/manuel_kroeter.webp" alt="Manuel Kröter" width="23.5%"></a>
  <a href="docs/assets/students/peter_vorlaufer.webp" title="Peter Vorlaufer"><img src="docs/assets/thumbs/peter_vorlaufer.webp" alt="Peter Vorlaufer" width="23.5%"></a>
  <a href="docs/assets/students/lukas_geyer.jpg" title="Lukas Geyer"><img src="docs/assets/thumbs/lukas_geyer.webp" alt="Lukas Geyer" width="23.5%"></a>
</p>

<p align="center">
  <sub>
    <strong>Row 1:</strong> Bernhard Rainer &middot; Christian Kössler &middot; Stefan Doppelbauer &middot; Michael Probst<br>
    <strong>Row 2:</strong> Florian Spechtenhauser &middot; Jean-Baptiste Kaiser (<a href="algorithms/pssmlt/">PSSMLT</a>) &middot; Michael Kammer &middot; Michael Rebec &middot; Silvana Podaras<br>
    <strong>Row 3:</strong> Bernhard Langer &middot; Manuel Kröter &middot; Peter Vorlaufer &middot; Lukas Geyer
  </sub>
</p>

### Beyond Path Tracing: Volumes & Virtual Ray Lights

Students also extended smallpaint to heterogeneous participating media (Woodcock tracking) and god-ray illumination (Virtual Ray Lights):

<table>
  <tr>
    <td align="center" width="33%"><a href="docs/assets/volumetric_1.webp"><img src="docs/assets/thumbs/volumetric_1.webp" alt="Georg Sperl - Volumetric Path Tracing 1" width="100%"></a><br><sub>Georg Sperl - <a href="algorithms/volumetric_pt/">Woodcock tracking</a></sub></td>
    <td align="center" width="33%"><a href="docs/assets/volumetric_2.webp"><img src="docs/assets/thumbs/volumetric_2.webp" alt="Georg Sperl - Volumetric Path Tracing 2" width="100%"></a><br><sub>Georg Sperl - <a href="algorithms/volumetric_pt/">Heterogeneous volumes</a></sub></td>
    <td align="center" width="33%"><a href="docs/assets/vrl.webp"><img src="docs/assets/thumbs/vrl.webp" alt="Michael Oppitz - Virtual Ray Lights" width="100%"></a><br><sub>Michael Oppitz - <a href="gui/smallpaint_vrl/">Virtual Ray Lights</a></sub></td>
  </tr>
</table>

---

## Watch the Code Walkthrough & Full Rendering Course

Want to see how all of this works line by line? Click below to watch my **Smallpaint Code Walkthrough lecture** from the TU Wien Rendering course:

<div align="center">

<a href="https://www.youtube.com/watch?v=cDi-uti2oLQ">
  <img src="docs/assets/lecture_walkthrough.jpg" alt="Watch TU Wien Rendering #29 - Path Tracing Implementation and Code Walkthrough on YouTube" width="560">
</a>

<br>

### [Watch Lecture #29: Smallpaint Code Walkthrough (YouTube)](https://www.youtube.com/watch?v=cDi-uti2oLQ)

### [Full TU Wien Rendering Course on My Website (All Lectures & Notes)](https://users.cg.tuwien.ac.at/zsolnai/gfx/rendering-course/)

</div>

The entirety of our Rendering course describing these light transport techniques is freely available:

- **Full Rendering Course Webpage:** [users.cg.tuwien.ac.at/zsolnai/gfx/rendering-course/](https://users.cg.tuwien.ac.at/zsolnai/gfx/rendering-course/)
- **Complete YouTube Lecture Playlist:** [TU Wien Rendering Course (YouTube)](https://www.youtube.com/playlist?list=PLujxSBD-JXgnGmsn7gEyN28P1DnRZG7qi)
- **Smallpaint GUI & New Features Tour:** [Smallpaint - an educational renderer, now with awesome new features! (YouTube)](https://www.youtube.com/watch?v=FVVtSLqG804)
- **Original Smallpaint Webpage:** [users.cg.tuwien.ac.at/zsolnai/gfx/smallpaint/](https://users.cg.tuwien.ac.at/zsolnai/gfx/smallpaint/)

---

## Watching It Converge

One of the classic joys of path tracing is watching an image emerge out of pure noise as you shoot more rays per pixel. Here is smallpaint running progressively from **1 spp** all the way to **1,024 spp** - the exact same knob you control with `params["spp"]`:

<div align="center">

<a href="docs/assets/convergence_spp.webp">
  <img src="docs/assets/convergence_spp.webp" alt="Smallpaint progressive convergence from 1 to 1,024 samples per pixel" width="520">
</a>
<br>
<sub>1 spp &rarr; 1,024 spp &nbsp;&middot;&nbsp; progressive convergence of the painterly path tracer</sub>

</div>

---

## Compile and Run

No external setup is needed for the standalone C++ files. On Linux:

```bash
g++ smallpaint_painterly.cpp -O3 -std=c++11 -fopenmp
./a.out
```

This writes `ray.ppm` (900x900). Swap in `smallpaint_fixed.cpp` to render the fixed path tracer:

```bash
g++ smallpaint_fixed.cpp -O3 -std=c++11 -fopenmp
./a.out
```

*Notes: On macOS, pass `-D__linux__` when compiling `smallpaint_painterly.cpp` (omit `-fopenmp` with Apple Clang for single-threaded builds, or use Homebrew `g++`); `smallpaint_fixed.cpp` needs no extra flag. On Windows with MinGW, if you run into DLL issues, add `-static-libgcc -static-libstdc++`.*

### Knobs and Switches

- Adjust `params["spp"]` to acquire a clearer or grainier picture of your choice.
- Pick a refraction index for the glass sphere with `params["refr_index"]`.
- Tinkering around with the rest of the code is completely up to you!

---

## What's in This Repository

| Path | Description |
| --- | --- |
| [`smallpaint_painterly.cpp`](smallpaint_painterly.cpp) | Original ~250-line painterly path tracer (with the Halton bug) |
| [`smallpaint_fixed.cpp`](smallpaint_fixed.cpp) | Fixed Monte Carlo path tracer (ONS, Russian Roulette, Schlick Fresnel) |
| [`algorithms/bvh/`](algorithms/bvh/) | PBRT-inspired Bounding Volume Hierarchy (Christian Machacek) |
| [`algorithms/pssmlt/`](algorithms/pssmlt/) | Primary Sample Space Metropolis Light Transport (Jean-Baptiste Kaiser) |
| [`algorithms/volumetric_pt/`](algorithms/volumetric_pt/) | Volumetric path tracing & Woodcock tracking for heterogeneous media (Georg Sperl) |
| [`algorithms/mis_1d/`](algorithms/mis_1d/) | 1D Multiple Importance Sampling demonstration in ~100 lines |
| [`gui/`](gui/) | Qt5 interactive GUI + Progressive Photon Mapping + Virtual Ray Lights (Michael Oppitz) |
| [`docs/`](docs/) | [Interactive mouse-over split showcase](https://twominutepapers.github.io/smallpaint/) and gallery |

### Features

- Implementation in ~250 effective lines of code
- Multi-threaded rendering thanks to the OpenMP library
- Some C++11 wizardry (`ty CsL!`)
- Quasi-Monte Carlo sampling using low-discrepancy Halton series
- Cosine importance sampling, soft shadows, antialiasing by integrating over the screen pixels
- Refractions, color bleeding, caustics
- Can be compiled into a binary with less than 4096 bytes ([an image of the full binary](docs/assets/smallpaint_binary.png))
- Extended algorithms: path tracing, volumetric path tracing, primary sample space Metropolis light transport, progressive photon mapping, virtual ray lights, and 1D multiple importance sampling
- ...and most importantly: a great painterly look. Hence, it is called *smallpaint*.

### Important Note

If you take a closer look at the source code, you may notice that smallpaint doesn't do any kind of tone mapping - it directly writes the measured contributions into the image file. Also, there are some magic constants used as scaling factors here and there.

When doing ray tracing, the goal is to compute the radiance returning to the eye along rays of light through each pixel of an image. As a last step, we map these values to - for example - RGB values for visualization. Trying to measure RGB intensities directly does not make any sense, and is also scientifically unacceptable. The reason for omitting this from smallpaint is solely to save a few lines of code. Your computer graphics professor would probably throw lightning bolts at you for this.

---

## Hand-Coded in 2010 - Intentionally Frozen

I hand-coded the original smallpaint in **2010** (when C++11 was still `-std=gnu++0x`), and my students at TU Wien added lots of great light transport algorithms over the years.

This repository is **intentionally frozen** so the code stays faithful to the TU Wien lectures, the ~250-line size, and the original painterly bug.

**Forks and tinkering are very welcome!** I love seeing people hack away at this - feel free to reuse the materials, port it to another language, break it in new ways, and go nuts. If you build something cool on top of smallpaint, drop me a message and it might get added as a link here!

---

## Changelog

- **2026.12.20:** Put smallpaint up on GitHub (hell has frozen over lol) under the `MITNC-1.0` (MIT + NO CLAUDE) license.
- **2023.01.07:** Lucas Franca added a [Rust implementation](https://github.com/hukasu/smallpaint). Thank you!
- **2020.02.26:** Original website archive released under the MIT license. Go nuts!
- **2018.06.25:** Michael Oppitz added a virtual ray lights implementation. Thank you!
- **2017.03.21:** Michael Oppitz added a full GUI around smallpaint and a progressive photon mapping implementation. Make sure to have a look at this, it's super fun to use. Thank you!
- **2015.05.26:** I added an implementation of multiple importance sampling for two Monte Carlo estimators in 1D. Kind thanks to Jaroslav Křivánek for pushing a fix as well!
- **2015.05.01:** Georg Sperl added [Woodcock-tracking](https://www.cs.cornell.edu/courses/cs6630/2012sp/notes/09volpath.pdf). It can render heterogeneous volumes like [this](docs/assets/volumetric_2.webp) and [this](docs/assets/volumetric_1.webp). Thank you!
- **2015.01.16:** Georg Sperl added a volumetric path tracing variant which is now included in the archive. Thank you!
- **2013.07.15:** Jean-Baptiste Kaiser added a neat implementation of Kelemen et al.'s Primary Sample Space Metropolis Light Transport (PSSMLT) algorithm. Good job, thank you!
- **2013.07.12:** Christian Machacek added a pbrt-inspired BVH implementation and lots of various other fixes. Thank you!
- **2013.05.18:** Christian Machacek added Russian Roulette path termination and other code improvements (included in `smallpaint_fixed.cpp`). Thank you!
- **2013.05.11:** Christian Hafner added Schlick's approximation to the Fresnel equation (included in `smallpaint_fixed.cpp`). Thank you!
- **2013.03.08:** Added the solution to the sampling problem as commented code, added `smallpaint_fixed.cpp` to the package, slight code cleanup.
- **2010.11.11:** Replaced `rand()` with `rand_r()` to fix performance issues on Linux systems.

---

## Community Contributions & Related Projects

- **Rust implementation:** [hukasu/smallpaint](https://github.com/hukasu/smallpaint) by Lucas Franca
- **Adam Celarek:** [celarek.at](https://celarek.at/) - author of the TU Wien course project *ViennaRenderer* on path tracing, bidirectional path tracing, and photon tracing

---

## BibTeX

If you made use of this work in your research or teaching, please consider adding the following citation:

```bibtex
@misc{Smallpaint,
  Author = {K{\'{a}}roly Zsolnai-Feh{\'{e}}r},
  Year   = {2018},
  Note   = {https://users.cg.tuwien.ac.at/zsolnai/gfx/smallpaint/},
  Title  = {Smallpaint: A Global Illumination Renderer}
}
```

---

## Thanks To

- [László Szirmay-Kalos](https://cg.iit.bme.hu/), my former computer graphics advisor
- [Michael Wimmer](https://www.cg.tuwien.ac.at/staff/MichaelWimmer), my computer graphics advisor at TU Wien
- [Kevin Beason](https://www.kevinbeason.com/) for the inspiring [smallpt](https://www.kevinbeason.com/smallpt/) renderer
- CsL for some C++11 wizardry (`ty CsL!`)
- Jochen Eisner for his remarks about `rand_r()` and lambda functions
- Jaroslav Křivánek for pushing a fix to the 1D MIS code
- The ompf.org forum for all the good people addicted to ray tracing and global illumination
- My students who have been hard at work to improve smallpaint and to add lots of goodies!

---

## License

This repository is released under the [**MIT + NO CLAUDE License (`MITNC-1.0`)**](LICENSE) - permissive MIT-style freedom for students, researchers, and tinkerers, while explicitly prohibiting use, crawling, or model training by Anthropic / Claude as defined in [`LICENSE`](LICENSE).

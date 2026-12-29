<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
  <img src="assets/logo-light.png" alt="blondeOS" width="420">
</picture>

**A computer should disappear.**

An open-source, Linux-based desktop built around glassmorphism and minimalism.

`Public beta expected December 2027. Not yet open to the public.`

Target minimum RAM: 1 GB (not yet measured).

[Vision](#vision) · [Principles](#principles) · [Planned features](#planned-features) · [Roadmap](#roadmap) · [Contributing](#contributing)

<img src="assets/desktop-concept.png" alt="blondeOS desktop concept" width="100%">

<sub>Design preview.</sub>

</div>

---

> [!NOTE]
> blondeOS is in development. There is no public release yet.

## Vision

Older computers are often retired while the hardware still works. Heavy desktops make them feel slow, and many light alternatives feel like a compromise.

blondeOS aims to close that gap: a desktop that respects modest hardware, looks considered and stays out of your way.

## Design language

- **Glassmorphism:** translucent, softly blurred surfaces that give depth.
- **Minimalism:** a quiet top bar, a focused dock and nothing without a purpose.

## Principles

| Principle | What it means |
| --- | --- |
| **Clear without a manual** | If a feature needs explaining, it needs redesigning. |
| **Resources belong to the user** | Every background process has to justify itself. |
| **Beautiful and fast** | Visual polish must not cost responsiveness. |
| **Linux for everyone** | Designed for people who never want to open a terminal. |

## Planned features

- **A calm desktop:** a focused panel, launcher and settings app.
- **Safe updates:** roll back if an update causes trouble.

## Technical direction

These are candidates under evaluation, not final decisions.

| Layer | Candidates |
| --- | --- |
| Base system | Debian, Arch Linux |
| Display protocol | Wayland |
| Compositor | labwc, Hyprland |

Choices will be made by testing on real, older hardware. Memory and boot-time figures will be published with the test machine and method.

## Roadmap

- [ ] **Phase 1: Research and design.** Choose the base and compositor, define the design language.
- [ ] **Phase 2: Core shell.** Panel, launcher and a first bootable image.
- [ ] **Phase 3: User experience.** Settings and essential apps.
- [ ] **Phase 4: Public alpha.** Testing with non-technical users on varied hardware.

## Contributing

Ideas, design feedback and hardware test reports are welcome. Please open an issue describing your suggestion, or your machine's processor, memory and graphics chip.

## Licence

A licence has not been selected yet. One will be added before code contributions are accepted.

---

<div align="center">

Created by **Areed Hassan**

</div>

<img src="./assets/profile.svg" width="100%" alt="Vahnivesh S Shine · @vahnivesh · Programmer at Team BareMetal">

I like building things that let you see how a system works. My favourite part is the handoff between hardware and software, when a sensor reading becomes something a person can act on.

[Selected projects](#selected-projects) · [How I build](#how-i-build) · [Team BareMetal](#team-baremetal)

## Selected projects

<a href="https://github.com/vahnivesh/Trinetra-BareMetal"><img src="./assets/trinetra.svg" width="100%" alt="Trinetra · Modular railway screening · Smart India Hackathon 2026"></a>

**Could one sensor module work on a robot, in an operator’s hand and at a fixed checkpoint?** That’s the question we explored with Trinetra at Smart India Hackathon 2026.

Our ESP32-C3 simulation combines a stand-in for a terahertz signal with gas sensor readings. An operator can review the signals together on a dashboard. Real-world detection accuracy still needs testing.

[Explore the demo ↗](https://trinetra-bare-metal.vercel.app/) &nbsp; · &nbsp; [Browse the source ↗](https://github.com/vahnivesh/Trinetra-BareMetal)

<details>
<summary><b>See how the three formats share one sensor core</b></summary>

The idea is to detach the sensing module and move it between devices as the screening task changes.

| Format | How it would be used |
| --- | --- |
| Mobile robot | Carry the module between screening locations. |
| Handheld unit | Let an operator check a specific area up close. |
| Fixed node | Monitor one designated location over time. |

</details>

<br>

<a href="https://github.com/vahnivesh/6sense"><img src="./assets/6sense.svg" width="49%" alt="6sense · View repository"></a>
<a href="https://github.com/vahnivesh/HeritagePin-BareMetal"><img src="./assets/heritagepin.svg" width="49%" alt="HeritagePin · People, places and stories · View repository"></a>

## How I build

I start with a question someone can answer by trying the prototype. For Trinetra, one of those questions is **what should the operator see when two sensors disagree?**

That’s why I like interactive simulations. I can change one input, follow it through the system and see where the interface leaves someone guessing.

## Team BareMetal

I worked on [Trinetra](https://github.com/vahnivesh/Trinetra-BareMetal) with **Sarang Warudkar**, **Om Spandan Patnaik**, **Macha Raghunandan**, **Shreya Nayak** and **Smitha Mallya**.

<p align="center"><a href="https://github.com/vahnivesh?tab=repositories">More of my repositories ↗</a></p>

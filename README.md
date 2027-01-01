<p align="center">
  <img src="images/icon.png" width="96" alt="">
</p>

<h1 align="center">E-Connect</h1>

<p align="center"><b>Your electronics and logic workbench, on your screen.</b><br>
Build a circuit, press Run and watch it work.</p>

<p align="center">
  <a href="#download"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#what-you-can-do"><b>What you can do</b></a> &nbsp;·&nbsp;
  <a href="#all-features"><b>All features</b></a> &nbsp;·&nbsp;
  <a href="#your-first-five-minutes"><b>First steps</b></a>
</p>

<p align="center">
  <img src="images/e-connect.gif" width="900" alt="A running counter in E-Connect. The digit on the display counts up while the logic analyser draws the signals.">
</p>

E-Connect is a desktop app for Windows and Linux in which you build and simulate circuits. Place parts on a canvas, wire them together and press Run. You see every signal, voltage and current while the circuit works, and you can flip switches and change values as it runs. Nothing can burn out.

It is made for beginners, students, teachers, hobbyists and engineers. You need no experience to start, because lessons, a quick reference and a guide to every component are built in.

## In short

- **Logic and electronics on one canvas.** A logic gate can switch a transistor, which can switch a relay and a lamp.
- **More than 170 components**, from a resistor to a small processor.
- **45 ready-made examples** to open, run and take apart.
- **65 lesson chapters** with live circuits, tests and medals.
- **Your first GPU kernel.** Write a small program, run it on a simulated GPU and watch every clock. Then go on to image filters and 3D triangles.
- **240 challenges.** Small puzzles in electronics, logic and kernels, from Beginner to Jedi Master, with badges and trophies.
- **Certificates and diplomas** in your name for what you complete, to save as a PDF.
- **Two voice guided tours.** About two minutes each, with captions: one from your first click to 3D triangles, and one about registers, memory and every kernel instruction.
- **Your own chips.** Turn a circuit into a chip, test it and use it again in other projects.
- **Your work stays on your computer**, as ordinary files in a folder that you choose.

## Download

| Your computer | Download | How to start |
| --- | --- | --- |
| **Windows** (64-bit) | Open the [newest release](https://github.com/NovaFemme/e-connect-updates/releases/latest) and click the file that ends in `.exe` | Open the file and follow the steps |
| **Linux**, any distribution (64-bit) | [E-Connect-linux.AppImage](https://github.com/NovaFemme/e-connect-updates/releases/latest/download/E-Connect-linux.AppImage) | Allow the file to run as a program in its properties, then open it |
| **Debian and Ubuntu** (64-bit) | Open the [newest release](https://github.com/NovaFemme/e-connect-updates/releases/latest) and click the file that ends in `.deb` | Open the file with your software installer |

Each download is about 100 MB. The installers are not digitally signed, so Windows may show a warning before it opens the file.

**Updates:** E-Connect looks here for a newer version when it starts, and asks before it downloads or installs anything. This works from version 1.11.0. If you have an older version, download the newest one once.

**Your name, your email and the user count:** E-Connect asks for your name, for your certificates, and an email address when it starts. Both stay on your computer and are not sent to anyone. To see how many people use E-Connect, and which version, the app downloads a tiny file from the [`usage` release](https://github.com/NovaFemme/e-connect-updates/releases/tag/usage) once after it is installed, once for each new version and once a month, and GitHub counts those downloads. No name, email or ID is sent. You can turn this off when E-Connect asks, or later in Settings.

## What you can do

### Mix logic and electronics

Two switches, a logic gate, a transistor, a relay and a lamp work together in one circuit. Wires show what they carry, and parts show their voltage and current.

<img src="images/logic-and-electronics.png" width="850" alt="Two logic switches drive an AND gate, which switches a transistor, a relay and a glowing lamp.">

### Measure as you would on a real bench

Connect an oscilloscope, a logic analyser, a voltmeter or an ammeter. Here an oscilloscope shows a capacitor as it charges and discharges.

<img src="images/oscilloscope.png" width="850" alt="An oscilloscope shows the square wave of the source and the curve of the capacitor voltage.">

You can also plot how a circuit treats every frequency. This is a low-pass filter, with its gain and phase below it.

<img src="images/frequency-response.png" width="850" alt="An active low-pass filter with its frequency response: gain and phase from 10 Hz to 100 kHz.">

### See the maths behind it

Place a Math display and choose a component. It shows the formulae, fills in the live values and gives the result.

<img src="images/math-display.png" width="850" alt="A Math display under an LED circuit shows Ohm's law for the resistor with live values.">

### Make your own chips and test them

Cast a circuit into a chip, keep it in My Components and use it wherever you need it. A run sheet then sets the inputs, reads the outputs and tells you which rows pass.

<img src="images/run-sheet.png" width="850" alt="A full adder made from two half adder chips. The run sheet below it passes all eight rows.">

Mark a run sheet as a QC test, and the chip shows in the component list whether it has passed. Part info gives the details: the test result, the number of NAND gates, the slowest response and where the part is used.

<img src="images/part-info.png" width="850" alt="Part info of a half adder: QC test passed, five NAND gates, slowest response three ticks.">

### Write your first GPU kernel

A kernel is a small program that a graphics chip runs many times at once. The Kernel development cycle is on the empty canvas and takes you there in four stages: run a ready example, change its code, find bugs step by step, and add a second worker. Below them are two more tracks, each with five chapters that open a wired circuit.

<img src="images/kernel-cycle.png" width="850" alt="The empty canvas with the button for the guided tour, the four stages of the Kernel development cycle, and the chapters about 2D filters and 3D triangles.">

Go through a kernel one clock at a time. The line that runs next lights up, the registers are shown above the code, and the wires on the canvas follow along. A guide beside the code explains each exercise, gives hints and checks your answer.

<img src="images/kernel-step.png" width="850" alt="A kernel stopped at clock 6. The current line is lit, and the registers of the worker are shown above the code.">

Then let two workers share one memory. The bar shows where the time goes, and a job that had to wait for the memory turns amber. Pin a run to see how many clocks your next version saves.

<img src="images/kernel-two-workers.png" width="850" alt="Two workers finish four jobs in 20 clocks. The bar shows compute, memory, waiting and dispatch, and one job is amber.">

**2D filters and parallel algorithms** goes on to pictures: a grid with rows and columns, edge detection, a blur, a sum that is shared between workers, and a memory plan in which nobody waits.

**3D triangles** shows how a 3D game gets onto your screen: which pixels lie inside a triangle, how they get smooth colours, and how near things hide far ones.

<img src="images/kernel-triangle.png" width="850" alt="A kernel has drawn a shaded triangle on a grid of 4 by 4 pixels, and the guide says that it is right.">

Fifteen E-Learn chapters explain the ideas behind it all, from job numbers to the Z-buffer.

<img src="images/kernel-lessons.png" width="850" alt="An E-Learn chapter about 3D triangles, with a button that opens its wired circuit.">

### Keep your mind busy with challenges

Not in the mood to plan a project? Pick a level, from Beginner to Jedi Master, and choose electronics, logic or kernels. Each of the 240 challenges gives you a task, a test that is already set up, and a hint if you ask for one. Some you build from nothing, others you finish or repair.

When your design passes, you see how it compares with the reference design. Complete all 20 of a type for a badge, and all three types of a level for its trophy.

<img src="images/challenges.png" width="850" alt="A completed challenge: a door that opens only when two keys are turned, built from two NAND gates. All four rows of the test pass, and the design is in line with the reference.">

### Let a tour show you around

Pick one of the two **Voice guided tours** on the empty canvas. Each explains its ideas in seven short scenes, with a voice and captions. You can pause it, go back or turn the sound off. The tour about registers and memory ends with a small kernel that you run one instruction at a time.

<img src="images/narrated-tour.png" width="850" alt="A scene of the narrated tour about 2D grids and filters, with captions below it.">

### Look up, explore and learn

| | |
| --- | --- |
| **E-Learn** has courses in logic, electronics, GPU kernels and the app itself, from beginner to advanced. | <img src="images/e-learn.png" width="560" alt="An E-Learn chapter about adding two bits."> |
| **E-Dex** explains every component: what it does, how to use it and common part numbers. | <img src="images/e-dex.png" width="560" alt="The E-Dex page of the NPN transistor."> |
| **E-Peek** is the quick reference, with formulae, tables, graphs, colour codes and pinouts. | <img src="images/e-peek.png" width="560" alt="The E-Peek page with the resistor colour code."> |

### Go from schematic to circuit board

Switch to the board view to place the parts and have the tracks routed for you. You can save a drawing at true size and a parts list.

<img src="images/circuit-board.png" width="850" alt="The board view of an LED flasher with a 555 timer. Every connection is routed.">

### Make it look the way you like

Choose one of five themes, each for day and night, or make your own with your colours, font and background picture.

<img src="images/themes.png" width="850" alt="The same circuit in four themes: Blueprint, Solder mask, Copper by day and Phosphor.">

## All features

**Build**
- Gates, flip-flops, counters, memories, 74HC and CMOS 4000 chips, and a small processor
- Resistors, capacitors, diodes, transistors, op-amps, 555 timers, motors, relays, displays and more
- A 16 × 8 ROM that you fill in a table
- Buses of 2, 4, 8 or 16 bits, with splitters and joiners
- Four wire styles, and Auto-format to tidy the layout
- Icons beside a new wire that add a matching input, output or terminal
- SPICE models from manufacturers for diodes and transistors (common model types)
- A preview of each component, with a picture of the gates, transistors or other parts inside it, if it has any

**Run and measure**
- Real time, slow motion or one step at a time
- Sliders beside components to change values while the circuit runs
- Values you change by dragging the number, as calm or as sensitive as you like, with a list for the unit
- Oscilloscope, logic analyser and meters
- Frequency response with Bode plots
- Sound from buzzers and loudspeakers
- Math display with live formulae
- A calculator that stays open while you build, for values with k, M and µ, resistors in parallel, and binary and hex

**Write kernels**
- A code editor with an instruction set that you can read beside it and change
- 16 guided exercises in three tracks that check your code on the circuit
- Full speed, slow motion or one clock at a time, with the registers of every worker
- A bar that shows compute, memory, waiting and dispatch, and comparison with a pinned run
- Hints in plain English that name the line
- A standard GPU circuit, added and wired with one button

**Test**
- Run sheets with steps, instructions, expected values and reports
- Filling a run sheet from a CSV file
- Tolerance runs, which show whether a circuit still works when its parts are not exact
- QC tests with a passed, failed or not done mark on each of your chips
- Checks that point out problems in a design

**Take on challenges**
- 240 tasks in four levels, each with its own test and a hint
- Your parts, speed and NAND gates beside those of the reference design, where they apply
- Badges and trophies in the top bar, which you can turn off
- Replay any challenge to improve your design
- Get a certificate for all 20 challenges of a type and level
- Follow a hint to the page in E-Peek that explains it, or to the voice guided tour for kernels

**Keep and reuse**
- Your own chips in My Components, sorted in categories
- Chips inside chips, as deep as you like
- Saving by itself once a project has a name, with earlier versions to go back to
- One file with all your projects, components and settings, as a backup or to move to another computer

**Make it yours**
- Themes, fonts and a background picture
- Suggestions while you type, based on what you typed before

## Your first five minutes

1. Install E-Connect and open it. It asks for your name and email address, and then a short tour shows you around.
2. Click the project name at the top left, choose **Open or examples…**, and pick an example such as **Traffic light**.
3. Watch it run. Click switches and move sliders to see what changes.
4. Start a new project and double-click the canvas to add your first component.
5. Drag from one terminal to another to connect two parts, then press **Run**.

Press **F1** for E-Peek, **F2** for E-Dex, **F3** for E-Learn and **F4** for the calculator at any time.

## Good to know

E-Connect is for learning, trying out ideas and planning. Its models are simplified: temperature is fixed, and only fuses can blow. Check a real circuit before you build it, especially one that uses mains voltage. The board view does not export Gerber files for a board factory.

The installers are in [Releases](https://github.com/NovaFemme/e-connect-updates/releases). The app reads the `latest` folder to find updates.

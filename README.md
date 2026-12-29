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
- **44 ready-made examples** to open, run and take apart.
- **50 lesson chapters** with live circuits, tests and medals.
- **Your own chips.** Turn a circuit into a chip, test it and use it again in other projects.
- **Your work stays on your computer**, as ordinary files in a folder that you choose.

## Download

| Your computer | Download | How to start |
| --- | --- | --- |
| **Windows** (64-bit) | Open the [`latest` folder](latest), click the file that ends in `.exe`, then click the download button | Open the file and follow the steps |
| **Linux**, any distribution (64-bit) | [E-Connect-linux.AppImage](https://github.com/NovaFemme/e-connect-updates/raw/main/latest/E-Connect-linux.AppImage) | Allow the file to run as a program in its properties, then open it |
| **Debian and Ubuntu** (64-bit) | Open the [`latest` folder](latest), click the file that ends in `.deb`, then click the download button | Open the file with your software installer |

Each download is about 100 MB. The installers are not digitally signed, so Windows may show a warning before it opens the file.

**Updates:** E-Connect looks here for a newer version when it starts, and asks before it downloads or installs anything. This works from version 1.11.0. If you have an older version, download the newest one once.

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

### Look up, explore and learn

| | |
| --- | --- |
| **E-Learn** has courses in logic, electronics and the app itself, from beginner to advanced. | <img src="images/e-learn.png" width="560" alt="An E-Learn chapter about adding two bits."> |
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

**Run and measure**
- Real time, slow motion or one step at a time
- Sliders beside components to change values while the circuit runs
- Oscilloscope, logic analyser and meters
- Frequency response with Bode plots
- Sound from buzzers and loudspeakers
- Math display with live formulae

**Test**
- Run sheets with steps, instructions, expected values and reports
- Filling a run sheet from a CSV file
- Tolerance runs, which show whether a circuit still works when its parts are not exact
- QC tests with a passed, failed or not done mark on each of your chips
- Checks that point out problems in a design

**Keep and reuse**
- Your own chips in My Components, sorted in categories
- Chips inside chips, as deep as you like
- Saving by itself once a project has a name, with earlier versions to go back to
- One file with all your projects, components and settings, as a backup or to move to another computer

**Make it yours**
- Themes, fonts and a background picture
- Suggestions while you type, based on what you typed before

## Your first five minutes

1. Install E-Connect and open it. A short tour shows you around.
2. Click the project name at the top left, choose **Open or examples…**, and pick an example such as **Traffic light**.
3. Watch it run. Click switches and move sliders to see what changes.
4. Start a new project and double-click the canvas to add your first component.
5. Drag from one terminal to another to connect two parts, then press **Run**.

Press **F1** for E-Peek, **F2** for E-Dex and **F3** for E-Learn at any time.

## Good to know

E-Connect is for learning, trying out ideas and planning. Its models are simplified: temperature is fixed, and only fuses can blow. Check a real circuit before you build it, especially one that uses mains voltage. The board view does not export Gerber files for a board factory.

This repository holds the newest installers and this page. The app reads the `latest` folder to find updates.

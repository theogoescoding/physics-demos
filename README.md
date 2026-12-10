# Interactive science demos for AQA GCSE

Demonstrations for an interactive whiteboard or projector, for Physics (AQA 8463), Biology (AQA 8461) and Chemistry (AQA 8462). Static files only: no internet connection, no installation and no build step.

## File structure

| File | What it is |
|---|---|
| `index.html` | Landing page (GitHub Pages opens it by default): Physics, Biology and Chemistry |
| `physics-demos.html` | The physics app: 25 experiments (12 tiles labelled as required practicals, covering practicals 1 to 10, and 13 demonstrations). Same name as before, so existing links still work |
| `biology-demos.html` | The biology app: 16 experiments (the 10 required practicals and 6 demonstrations) |
| `chemistry-demos.html` | The chemistry app: 13 tiles (the 8 required practicals and 5 demonstrations; RP5 has two methods on one tile) |
| `README.md` | This file |

Each app is one self-contained file with its own copy of the styling and shared parts (sidebar, graphs, full screen mode, graph reveal, worksheets). There is no `shared.css` or `shared.js`, so each app works on its own. The cost: a change to the shared parts has to be made in all three files.

The experiment counts on the landing page are typed into `index.html`; update them when you add an experiment. Each app's home screen has an **← All subjects** button back to the landing page (it needs `index.html` in the same folder).

Light / dark and text size are shared between the apps when the browser allows it.

The sections below describe the physics app unless they say otherwise. The screen layout, sidebar, full screen mode, graph reveal and worksheets work the same way in the biology app. See "The biology app" and "The chemistry app" near the end.

## Opening the app

1. Double-click `index.html` (or `physics-demos.html` / `biology-demos.html` / `chemistry-demos.html` directly). It opens in your default browser (Chrome, Edge or Firefox).
2. Click a tile on the home screen. The tiles are grouped by topic: Energy, Electricity, Magnetism, Waves, Forces, Matter, Radioactivity, Motion.
3. Use **A− / A+** to change the text size, and **☾ Dark** to switch to a dark background. The browser remembers both choices. **⤢ Browser full screen** hides the browser's toolbars and keeps everything else on screen. To make an experiment fill the screen, use its own **⛶ Full screen** button (see "Full screen mode" below).

On a laptop-width screen (narrower than 1500 pixels) the header buttons and the experiment's **⛶ Full screen** button shrink to their icons (☾, ⤢, ⛶) to keep everything on one line. Hover over a button to see its name.

You can copy the file onto a USB stick or another computer: it works wherever it's opened.

## What's new in this version

| Feature | Where | What it does |
|---|---|---|
| **⛶ Full screen** | Every experiment | Hides the graph and the sidebar so the experiment fills the screen. Every control stays (see below) |
| **Graph reveal** | Every graph with a line of best fit or bars | The graph shows only the data points at first. **Show line of best fit** (or **Show bars**) above the graph reveals them; the same button hides them again |
| **Simple** ripple view | Waves in a ripple tank | Plain lines marking the wave crests, as on exam papers. **Ripple tank view** (the shaded look) is still the default |
| Wavefronts and total internal reflection | Refraction | Two new diagrams: **Wavefronts (Higher)** and **Glass → air (TIR)** |
| Variable resistor (rheostat) | Resistance of a wire | A 0–20 Ω rheostat slider in series with the wire, to keep the current steady |
| Longer motion graphs | Distance–time and velocity–time graphs | Every journey now runs for 30 s, so the graphs show where they end up. New journey: "Speeding up smoothly to a top speed" |
| New experiment | Energy | **Energy stores: lifting and dropping a ball** (replaces the swinging pendulum) |
| New experiment | Electricity | **LDRs and thermistors** |
| New experiment | Waves | **Depth and wave speed** |
| New experiment | Waves | **Speed of sound by echo** |
| **Show required practicals only** | Every home screen | A toggle (off by default, remembered for the tab's session) that hides the demonstrations and shows only the required practicals, with a count |
| **Required practical / Demonstration labels** | Every experiment | Each tile, header and worksheet says **Required practical N** or **Demonstration** (see "Required practicals only, and the Demonstration label") |
| Five new demonstrations | Biology | Monohybrid cross, natural selection, predator–prey cycles, blood glucose, mitosis |
| Five new demonstrations | Chemistry | Conservation of mass, ionic bonding, Group 1 metals with water, reversible reactions and equilibrium (Higher tier), rusting |

## Required practicals only, and the Demonstration label

**The toggle.** The top of every home screen has **Show required practicals only**, with a count beside it ("Showing all 25 · 10 required practicals", or "Showing 12 of 25 · 10 required practicals" when it is on).

- It is **off** when the app first opens.
- When it is on, every experiment labelled **Demonstration** is hidden and only the **Required practical** ones are shown. The topic headings stay; a topic with no required practical says "No required practicals in this topic."
- The choice is kept **for the browser tab's session only** (`sessionStorage`): it survives a reload and moving between experiments and the home screen in the same tab, and is forgotten when the tab is closed. It is never saved to the computer. If the browser blocks storage the toggle still works until the page is reloaded.
- It is the same in all three apps. The counts are worked out from the experiment labels, so they cannot drift from what is on screen. The landing page counts are typed into `index.html` and were checked against them.

**Labels.** Every experiment is either **Required practical N** (shown on its tile, in the header and on its worksheet) or **Demonstration**. Every demonstration says **Not an AQA required practical**. The five new biology demonstrations, the five new chemistry demonstrations and the existing biology enzyme-and-temperature demonstration also show "Values are made up to show the method. They are not measured data." on screen and on the worksheet.

### Physics: which practical each experiment is

The numbers are those on AQA's Physics (8463) required practical list, checked against AQA's published list during this update: RP1 specific heat capacity, RP2 thermal insulation (Physics only), RP3 resistance, RP4 I–V characteristics, RP5 density, RP6 force and extension, RP7 acceleration, RP8 waves, RP9 light (Physics only), RP10 infrared radiation. This is a different order from the provisional list in the brief (which had density as RP4 and infrared as RP3); the app already used AQA's order, so no number was changed and **no experiment was renamed**.

| # | Experiment | Label on the tile and worksheet |
|---|---|---|
| 1 | Specific heat capacity | **Required practical 1**: Specific heat capacity |
| 2 | Thermal insulation | **Required practical 2**: Thermal insulation (Physics only) |
| 3 | Energy transfers and efficiency | Demonstration: energy and efficiency |
| 4 | Energy stores: lifting and dropping a ball | Demonstration: energy stores and transfers |
| 5 | I–V characteristics | **Required practical 4**: I–V characteristics |
| 6 | Series and parallel circuits | **Required practical 3**: Resistance (resistor mode) |
| 7 | Resistance of a wire | **Required practical 3**: Resistance (length of a wire) |
| 8 | LDRs and thermistors | Demonstration: sensing circuits |
| 9 | The motor effect | Demonstration: the motor effect, higher tier |
| 10 | Electromagnetic induction | Demonstration: induced potential, Physics only |
| 11 | Refraction through a glass block | **Required practical 9**: Light (Physics only) |
| 12 | Infrared radiation | **Required practical 10**: Infrared radiation |
| 13 | Waves in a ripple tank | **Required practical 8**: Waves (ripple tank) |
| 14 | Waves on a string | **Required practical 8**: Waves (waves in a solid) |
| 15 | Depth and wave speed | Demonstration: supports required practical 8 (waves) |
| 16 | Speed of sound by echo | Demonstration: measuring the speed of sound |
| 17 | Forces and acceleration | **Required practical 7**: Acceleration |
| 18 | Free fall and air resistance | Demonstration: falling objects, terminal velocity |
| 19 | Hooke's law: springs | **Required practical 6**: Force and extension |
| 20 | Momentum and collisions | Demonstration: momentum |
| 21 | Moments and levers | Demonstration: moments |
| 22 | Pressure in liquids | Demonstration: pressure in a fluid, Physics only |
| 23 | Density | **Required practical 5**: Density |
| 24 | Radioactive decay and half-life | Demonstration: radioactive decay model |
| 25 | Distance–time and velocity–time graphs | Demonstration: motion graphs |

That is 12 required-practical tiles covering practicals 1 to 10 (RP3 and RP8 each have two tiles) and 13 demonstrations. The wire-resistance experiment is a required practical: AQA's RP3 covers the resistance of a wire and of resistors in series and parallel, so both tiles carry the RP3 label.

**Titles still to check:**

- *Series and parallel circuits* is labelled RP3 because the resistor mode of AQA's RP3 is resistors in series and parallel. Its title does not say "resistance".
- *Refraction through a glass block* covers the glass-block part of RP9 only (not reflection from different surfaces).
- *Waves on a string* is labelled RP8 (waves in a solid). *Depth and wave speed* is a demonstration that supports RP8, and is labelled that way rather than as an RP.
- *Energy stores*, *LDRs and thermistors*, *Speed of sound by echo*, *Depth and wave speed* and *Total internal reflection* (inside the refraction experiment) were treated as supporting demonstrations, as in the brief. Their tiles show a short note.
- The tier text ("Tier: to confirm against AQA 8463") is still a placeholder, as before.

## The experiment screen

Each experiment screen has three parts, and everything you need to run the experiment fits on one screen without scrolling.

| Part | What's in it |
|---|---|
| **Left: run the experiment** | Predict, Compare, Ideal / Realistic, any view switches (for example **LDR circuit / Thermistor circuit**) and **⛶ Full screen** at the top. Then the diagram, the run buttons, every slider, drop-down and switch, and the **Show:** overlay buttons |
| **Middle: results** | The graph (with its tabs and the reveal button), the equation, the live values, and **＋ Record reading** with a count of the readings so far |
| **Right edge: the sidebar** | A column of five buttons that open extra panels (see below) |

The diagram grows and shrinks to fill the space the controls leave, so experiments with more controls have a slightly shorter diagram.

Each slider shows its value. Its range (for example 0 to 20 N) appears when you hover over it.

### Full screen mode

Press **⛶ Full screen** (top right of the left column) on any experiment.

- The graph column and the sidebar are hidden, and the experiment fills the screen. The browser goes into full screen too.
- Every control needed to run the experiment stays visible and usable: the run, Step and Reset buttons, Speed, Predict (and its Reveal answer), Compare, Ideal / Realistic, the view switches, every slider and drop-down, and the **Show:** buttons. A small **＋ Record** button appears next to Speed, so you can still take readings.
- Press **✕ Exit full screen**, or **Esc**, to bring the graph and sidebar back.
- Nothing is reset: a running experiment keeps running, and every setting and reading is kept.

### Graph reveal: points first

On every graph with a line of best fit (or a curve of best fit), or with bars, only the data points are plotted at first. Bars are shown as crosses at their tops.

- **Show line of best fit** (or **Show bars**), at the right-hand end of the graph tabs, reveals them, along with the notes that give the answer away (for example "gradient = 1.00 m/s² per N").
- The same button (now **Hide …**) hides them again.
- Each graph remembers its own setting until the page is closed.
- Live traces that are the data themselves (for example the velocity–time graph as the trolley moves, or energy against time for the falling ball) are always drawn as lines, so they have no reveal button.

### The sidebar

The five buttons down the right-hand edge each open one panel:

| Button | Panel |
|---|---|
| **x = Variables** | Each equation with what every symbol means and its unit |
| **💡 Key idea** | The main idea in one paragraph |
| **⚠ Common mistake** | A common misconception and why it's wrong |
| **≈ Assumptions** | What the simulation simplifies |
| **▦ Data table** | The results table, with Undo, Clear, Copy table and Download CSV |

- Click a button to open its panel; click it again (or the panel's **×**) to close it.
- You can open as many panels as you like at once. They stack over the graph, and the column scrolls if they don't all fit.
- All panels start closed each time you open an experiment, so the graph and the equation are what the class sees first.

### Controls on every experiment

| Control | What it does |
|---|---|
| Run button, ⏭ Step, ↺ Reset | Run or pause, move on one step, back to the start. Many experiments rename the run button (for example **Switch heater on**, **Let go**, **Clap**) |
| Speed | ¼× to 5× |
| ❓ Predict | Full-screen question with a hidden answer. **Set it up and close** sets the simulation up so the class can test their prediction |
| ⇆ Compare | Two set-ups side by side (where it makes sense) |
| Ideal / Realistic | Switches between a simplified version and a more realistic one. A short note explains the difference |
| View switches | Change what the diagram shows, for example **Ripple tank view / Simple** or **LDR circuit / Thermistor circuit** |
| ⛶ Full screen | See "Full screen mode" above |
| Show: … | Turns arrows, values, equations and graph extras on or off |
| Dashed circles on the diagram | Things you can drag or click |
| ＋ Record reading | Adds a row to the results table (open **▦ Data table** in the sidebar to see it). From the table, **Copy table** pastes into Excel or Word and **Download CSV** saves a file. Suggested units and significant figures are shown above each table |
| 🖨 Print worksheet | Opens the worksheet selection screen (see below) |

Keyboard shortcuts: **Space** start/pause, **S** step, **R** reset, **P** predict, **Esc** close the pop-up or leave full screen mode.

## Printing a student worksheet

Press **🖨 Print worksheet** (shown as **🖨 Worksheet** on a laptop) on any experiment. A selection screen opens with a live preview of the printout on the right.

**Always included** (cannot be removed):
- title, topic and AQA reference
- name, class and date boxes
- aim
- method as short numbered steps
- variables table: independent, dependent and control. Students write in the variables; the suggested units are printed.
- equation with blanks to fill in, plus a table of its symbols, quantities and units
- assumptions
- results table: headings with units, and blank rows
- graph area: blank 2 mm graph paper with labelled axes and units

**Add-ons** (tick or untick each one; **Predict** and **Evaluation** are ticked to start with):

| Add-on | What it adds |
|---|---|
| Predict | A question to answer before the experiment, with space for a prediction and a reason |
| Graph-reading questions | Two or three questions on the gradient, intercept or area of the graph. For infrared radiation, which uses a bar chart, the questions are about reading the bar chart |
| Worked example | A calculation with the first steps shown and the last step left for students |
| Key idea box | The Key idea from the app |
| Common mistake question | “Which of these statements is true?” with four tick boxes |
| Evaluation | Prompts about uncertainty, anomalous results and improvements, with writing lines |

Your ticks are kept while the page is open, so you can print several experiments with the same choices.

**Checking before you print.** Use **Preview: Student worksheet / Answer key** to switch between the two documents. The number of pages each will print is shown next to the switch. Most worksheets are 3 pages with the default add-ons, and 4 with every add-on. Resistance of a wire is a page longer (4 and 5).

**Teacher answer key.** **🖨 Print answer key** prints a separate document. It contains the answers to every blank and question on the worksheet you have chosen: the variables, the completed equations, what the results and graph should show, and answers for each ticked add-on. Every page is headed **TEACHER ANSWER KEY**. It prints on its own, so it never ends up in a pile of student copies.

**Print settings.** The worksheet always prints in black and white on A4 portrait, with its own page numbers in the footer of every page. Sections are never split across pages. In the print window:
- choose your printer, or **Save as PDF**
- leave **Scale** at 100% (default)
- **Background graphics** can stay off; the worksheet doesn't need it
- in Firefox, untick **Print headers and footers** if the browser adds its own

The worksheet describes the real class practical, not the simulation. Its text is in section **3b. WORKSHEET TEXT** of the file (see "Changing the settings").

## AQA references to confirm

The tiles, the header badge and the printed worksheets give each required practical as **Required practical N: name** (for example "Required practical 7: Acceleration"). Experiments that are not required practicals print "Demonstration" with a short note. See "Required practicals only, and the Demonstration label" above for every experiment and for the numbering. The numbering was checked against AQA's published list for 8463 during this update, but please check it again against the specification version you teach.

**Still to confirm:** the tier text ("Tier: to confirm against AQA 8463") is a placeholder; the "Physics only" and "higher tier" notes were written from the specification as read, not from a checked source; and the titles listed under the physics label table above.

**The brief's provisional list against AQA's numbers.** The provisional list in the brief differed from AQA's from RP3 onward. The app already used AQA's numbers, so nothing was renumbered or renamed.

| Experiment | Number in the brief | AQA 8463 number (used) |
|---|---|---|
| Specific heat capacity | RP1 | RP1 |
| Thermal insulation | RP2 | RP2 |
| Resistance (wire, and resistors in series and parallel) | not listed (asked to check) | **RP3** (a required practical) |
| I–V characteristics | RP10 | RP4 |
| Density | RP4 | RP5 |
| Hooke's law (force and extension) | RP5 | RP6 |
| Forces and acceleration | RP6 | RP7 |
| Waves in a ripple tank | RP7 | RP8 |
| Waves on a string | RP8 | RP8 (the same practical as the ripple tank) |
| Refraction through a glass block | RP9 | RP9 |
| Infrared radiation | RP3 | RP10 |

## The experiments

The number is the experiment's position on the home screen.

| # | Topic | Experiment | AQA required practical | Drag or click |
|---|---|---|---|---|
| 1 | Energy | Specific heat capacity | **RP1 Specific heat capacity** | Power supply (drag up/down for power) |
| 2 | Energy | Thermal insulation | **RP2 Thermal insulation** (Physics only) | Click a beaker for the close-up |
| 3 | Energy | Energy transfers and efficiency | — | The split in the Sankey diagram |
| 4 | Energy | **Energy stores: lifting and dropping a ball** (new) | — (energy stores and transfers) | The ball (lift and lower) |
| 5 | Electricity | I–V characteristics | **RP4 I–V characteristics** | Power supply (drag up/down) |
| 6 | Electricity | Series and parallel circuits | **RP3 Resistance** (resistor mode: resistors in series and parallel) | Click bulbs to unscrew; click the switch |
| 7 | Electricity | Resistance of a wire | **RP3 Resistance** (length of a wire) | The sliding crocodile clip |
| 8 | Electricity | **LDRs and thermistors** (new) | — (sensing circuits) | — |
| 9 | Magnetism | The motor effect | — (higher tier) | Click the wire to reverse the current; click a magnet to swap the poles |
| 10 | Magnetism | Electromagnetic induction | — (Physics only, higher tier) | The magnet ("Drag it yourself" mode) |
| 11 | Waves | Refraction through a glass block | **RP9 Light** (Physics only) | Ray box (angle); entry point. In **Glass → air (TIR)**: the ray box |
| 12 | Waves | Infrared radiation | **RP10 Infrared radiation** | Click a cube face; drag the detector |
| 13 | Waves | Waves in a ripple tank | **RP8 Waves** (ripple tank) | Both ends of the ruler |
| 14 | Waves | Waves on a string | **RP8 Waves** (waves in a solid) | The pulley (string length) |
| 15 | Waves | **Depth and wave speed** (new) | — (linked to RP8 Waves) | — |
| 16 | Waves | **Speed of sound by echo** (new) | — | — |
| 17 | Forces | Forces and acceleration | **RP7 Acceleration** | The applied-force arrow |
| 18 | Forces | Free fall and air resistance | — | The falling objects (drop height) |
| 19 | Forces | Hooke's law: springs | **RP6 Force and extension** | Masses: from the bench onto the hanger, and off |
| 20 | Forces | Momentum and collisions | — (higher tier) | Velocity arrows (before Go) |
| 21 | Forces | Moments and levers | — | The weights along the beam |
| 22 | Forces | Pressure in liquids | — (Physics only, higher tier) | The pressure sensor (depth) |
| 23 | Matter | Density | **RP5 Density** | The object: onto the balance, into the measuring cylinder |
| 24 | Radioactivity | Radioactive decay and half-life | — (model demonstration) | — |
| 25 | Motion | Distance–time and velocity–time graphs | — | The car (when paused, to look back in time) |

All ten AQA 8463 required practicals are covered. A "—" in the third column means the experiment is labelled **Demonstration** (see "Required practicals only, and the Demonstration label" above for its exact label). The RP numbers match the labels on screen and on the worksheets.

The equations use the AQA equation-sheet forms and symbols, and g = 9.8 N/kg. Where the app shows an equation that is **not** on the AQA sheet (R = ρL ⁄ A, λ = 2L ⁄ n, N = N₀ × (½)ⁿ, v = √(g d), sin c = 1 ⁄ n), it says so on screen.

### The new and changed experiments

**4. Energy stores: lifting and dropping a ball.** Lift the ball (0–2 m) with the slider or by dragging it, then press **Let go**. Bars show the kinetic, gravitational potential and thermal stores and the total, with readouts.
- **Lifting / holding:** kinetic is zero. The hand transfers energy in, so gravitational potential and total rise only while you lift. Lifting starts a new trial (thermal back to zero).
- **Falling:** kinetic rises as gravitational potential falls. In **Ideal** mode thermal stays zero during the fall; in **Realistic** mode air resistance fills it. The total stays constant.
- **At the floor:** kinetic falls to zero and the energy goes to the thermal (and sound) store, in both modes. **Bounce** is off unless chosen.
- The key message ("As the ball rises, the kinetic energy store decreases and the gravitational potential energy store increases") is always on screen. A fall takes under a second: use Speed ¼×.

**8. LDRs and thermistors.** Switch between **LDR circuit** and **Thermistor circuit**.
- **The circuit:** a fixed resistor in series with the sensor, an ammeter, and two voltmeters, each labelled with what it measures (V₁ across the fixed resistor, V₂ across the LDR or thermistor).
- **Sliders:** light level, or temperature, plus the fixed resistor and the supply p.d. **Run** slowly fades the light, or warms the water bath.
- **What it shows:** in the dark the LDR's resistance rises, so the current falls, V₂ rises and V₁ falls. A hotter thermistor does the opposite.
- **Notes on screen:** "V₁ + V₂ = … = supply p.d.". **Second ammeter** (under Show:) puts a second ammeter after the components. It reads the same, to address the misconception that current is used up in a resistor.

**11. Refraction.** Three diagrams, each with a heading on the diagram saying what it shows:
- **Rays: air → glass.** The original ray diagram, unchanged.
- **Wavefronts (Higher).** Labelled **HIGHER TIER** on screen. Water waves crossing from deep to shallow water: the crest lines bend at the boundary, with the speed, wavelength and change of direction marked.
- **Glass → air (TIR).** A semicircular block. The ray bends away from the normal, grazes the surface at the critical angle, and is totally internally reflected above it. It has its own angle slider (to 0.1°), a **Set i to the critical angle** button, and the critical angle from sin c = 1 ⁄ n (glass 41.8°).

**15. Depth and wave speed.**
- **Measuring speed:** water depth 5–25 mm. A wave is timed across a marked 0.50 m with a stopwatch, either automatically or by pressing the stopwatch button yourself. Realistic mode adds reaction time.
- **Results:** the table shows depth, distance, time and speed = distance ÷ time. The graph plots speed against depth (deeper is faster).
- **Frequency (count waves):** counts the waves passing a point for 10 s to find the frequency, and explains on screen that this doesn't give the speed on its own.

**16. Speed of sound by echo.**
- **The set-up:** a student 5–100 m from a wall claps, and the stopwatch times the echo. The animation is shown 10× slower than real life.
- **On the diagram:** the distance to the wall, and the total distance there and back (2 × d).
- **The calculation:** speed = 2d ÷ t, compared with the expected 340 m/s.
- **Too close:** below 17 m a warning shows, because the echo returns in under 0.1 s and can't be heard separately. Readings can't be recorded there.
- **Results:** a data table, and a graph of total distance against time.

**13. Waves in a ripple tank.** **Simple** shows plain crest lines on a plain background, with "deep water" and "shallow water" labelled. The boundary, frequency, wavelength, speed, ruler and stroboscope all work in both views.

**7. Resistance of a wire.** A variable resistor (rheostat) slider, 0–20 Ω, is in series with the wire and the 2 Ω protective resistor. The ammeter measures the current and the voltmeter is across the wire only. A note under the mode buttons explains how to use the rheostat to keep the current the same small value at every length. The rheostat setting is recorded in the table, and the worksheet method includes it.

**25. Distance–time and velocity–time graphs.** The time axis now runs to 30 s for every journey, and the whole of it shows from the start. After its last stage each car carries on at a steady speed (or stays stopped). The graphs end in a straight line with a constant gradient, or a flat line. The new journey "Speeding up smoothly to a top speed" (15 m/s) shows the gradient levelling off.

## What's simplified (also shown on screen in the ≈ Assumptions panel)

**Energy**
- **Specific heat capacity:** the block is the same temperature throughout, and the heater power is constant.
  - Ideal: no losses.
  - Realistic: the heater warms up first, and energy is lost to the room in proportion to the temperature difference, so the calculated c comes out too big.
  - Runs 20× faster than real time.
- **Thermal insulation:** each material has typical rates for conduction, convection and radiation. More layers slow conduction; a lid cuts convection and evaporation.
  - Ideal: Newton's law of cooling.
  - Realistic: adds evaporation, T⁴ radiation, and readings to 0.5 °C.
  - Runs 30× faster than real time.
- **Efficiency:** devices have typical steady powers. All wasted energy ends up warming about 60 kg of air in the room.
- **Energy stores (ball):** the ball moves only vertically; gravitational potential energy is measured from the floor. Realistic mode uses a drag force c × v², exaggerated so it shows in a 2 m fall. A bounce keeps 0.7 of the speed.

**Electricity**
- **I–V and circuits:** ideal meters, a model lamp and diode, and bulbs treated as 12 Ω resistors.
- **Resistance of a wire:** a uniform wire with a 2 Ω protective resistor and a 0–20 Ω rheostat in series. Realistic mode adds 0.15 Ω contact resistance at the clips (so the R–L line misses the origin), wire heating (mainly copper), and meter resolution.
- **LDRs and thermistors:** ideal meters. LDR resistance = 100 kΩ × (lux)^−0.75, with the light slider running from 1 lux to 10 000 lux. The thermistor is a typical NTC type: 10 kΩ at 25 °C, about 34 kΩ at 0 °C and 0.7 kΩ at 100 °C.

**Magnetism**
- **Motor effect:** a uniform field at right angles to the wire, which is seen end-on (⊙ out of the screen, ⊗ into it).
- **Induction:** a simple model of the magnet's field through the coil, using Faraday's law (not needed for GCSE). The voltmeter is centre-zero.

**Waves**
- **Refraction:**
  - **Wavefronts:** water waves at 6 Hz, 0.30 m/s in deep water and 0.18 m/s in shallow water (the ripple tank values).
  - **Glass → air:** the light enters the semicircular block along a radius, so it doesn't bend on the way in. The weak reflection below the critical angle uses the Fresnel equations.
- **Infrared:** "emitting ability" values are matt black 0.95, shiny black 0.88, matt white 0.84 and shiny silver 0.05. Real white paint emits infrared almost as well as black paint; this is noted on screen. Absorption plates heat up according to the same values, with wax melting at 50 °C. The absorption test runs 10× faster.
- **Ripple tank:** waves travel at 0.30 m/s in deep water and 0.18 m/s in shallow water, whatever the frequency. Bright lines are crests (in the Simple view, every line is a crest).
- **String:** μ = 2 g/m and tension = m g. The vibration is shown slowed right down. Travelling-wave mode assumes the far end absorbs the wave.
- **Depth and wave speed:**
  - Shallow-water waves travel at v = √(g × depth), which is not on the AQA sheet. 9 mm gives 0.30 m/s, matching the ripple tank.
  - The depth is the same everywhere, and the wave keeps its speed and shape.
  - Realistic mode delays each stopwatch press by 0.15–0.30 s.
  - The side view exaggerates the depth.
- **Echo:**
  - Sound travels at 340 m/s.
  - The wall reflects well and there are no other echoes.
  - The echo is only heard separately if it arrives at least 0.1 s after the clap.
  - Realistic mode delays each stopwatch press by 0.15–0.30 s.

**Forces**
- **Momentum:** a straight, level track, with bumpers that push for 0.06 s. Right is positive. Realistic mode adds rolling friction (an external force).
- **Moments:** the beam is weightless with the pivot in the middle. Realistic mode adds pivot friction.
- **Pressure:** the liquid's density is uniform. Realistic mode adds atmospheric pressure (101 000 Pa). Water-jet speeds follow from the pressure at each hole, ignoring air resistance.

**Matter**
- **Density:** 1 cm³ of water has a mass of 1 g. Realistic mode reads the balance to 0.1 g, the cylinder to 1 cm³ and the ruler to 1 mm, and a floating object displaces only its own mass of water unless you push it under.

**Motion**
- **Motion graphs:** every journey runs for 30 s. Each stage has a constant acceleration, except "Speeding up smoothly", where the speed approaches 15 m/s gradually (time constant 4 s).

## Changing the settings

Open `physics-demos.html` in a text editor (Notepad works) and search for these:

- **`1. SETTINGS`**: g and air density, and `ROOM_TEMP` (room temperature).
- **`DEFAULTS`** and **`CONTROLS`** inside each experiment: starting values and slider ranges (`min`, `max`, `step`, `unit`).
- **`keyIdea`**, **`mistake`**, **`assumptions`**, **`predict`**: the teaching text.
- **`views`** (optional, inside an experiment): the switches in the top row, such as **Ripple tank view / Simple**.
- **`3b. WORKSHEET TEXT`**: everything the printed worksheet says, one block per experiment (for example `fma: { ... }`). The comment at the top of the section explains each part:
  - `aim`, `method`: the practical
  - `variables`: names and suggested units
  - `formula`: each line with `___` where a blank goes, followed by its answer for the answer key
  - `results`, `graph`: table headings and axis labels
  - `predict`, `graphQs`, `worked`, `mistakeQ`, `evaluation`: each question with its answer for the key
  - `rows` and `lines`: how much writing space there is
- **`eqBar`** (optional, inside an experiment): what the equation strip under the graph shows, when the experiment's "equations" are statements rather than formulas (used for radioactive decay and electromagnetic induction).
- Data tables you can edit, by experiment:

| Experiment | Data to edit |
|---|---|
| Specific heat capacity | `SHC_MATERIALS` |
| Thermal insulation | `INSULATORS` |
| Energy stores | `BALL_AIR`, `BALL_HMAX`, `BALL_BOUNCE` |
| Infrared radiation | `SURFACES` |
| Density | `DENSITY_MATERIALS` |
| Resistance of a wire | `WIRE_MATERIALS`, `WIRE_RS` (protective resistor) |
| LDRs and thermistors | `SENSOR` |
| Ripple tank | `RIPPLE` |
| Refraction (wavefronts) | `WAVEFRONT` |
| Depth and wave speed | `DEPTH` (tray size, marked distance, counting time) |
| Speed of sound by echo | `SOUND_SPEED`, `ECHO_GAP` (0.1 s), `ECHO_SLOW` |
| Waves on a string | `STRING_MU` |
| Efficiency | `DEVICES` |
| Pressure in liquids | `LIQUIDS` |
| Free fall | `SHAPES` |
| Hooke's law | `SPRINGS` |
| I–V characteristics | `COMPONENTS` |
| Refraction | `MATERIALS` |
| Motion graphs | `JOURNEYS`, `JOURNEY_TIME` |
| Radioactive decay | `DECAY_CHANCES` |

Save the file and refresh the browser to see the changes. The experiment numbers in the code comments show the order the experiments were added, not the home-screen order.

## Adding a new experiment

Every experiment is one `register({ ... })` block in section **3. EXPERIMENTS**. Its `topic` decides which group it appears in on the home screen.

1. Copy an existing block that is closest to what you want. "Forces and acceleration" (`id: 'fma'`) is the simplest template.
2. Change `id`, `topic` (one of the eight topics), `title`, `equationShort` and `rp`.
3. Fill in the parts. The comment at the top of section 3 explains each one:
   - `defaults`, `controls`: the settings and sliders
   - `reset()`, `step(dt)`, `finished()`: the simulation. Put the equations in `Object.assign(Physics, {...})`, where the self-test can check them
   - `drawDiagram(ctx, w, h, C)`: draws the apparatus. Helpers: `arrow()`, `wavyArrow()`, `label()`, `addHandle()` for draggable or clickable things, `drawStopwatch()`, and `Circuit.*` for circuit symbols (including `rheostat`, `ldr` and `thermistor`)
   - `drawGraph(canvas, id, C)`: calls `plot()` with lines, points, bars or shading (or two graphs in one canvas). Mark a line of best fit, a curve of best fit, or a note that gives the answer away with `fit: true`, so it waits for the reveal button. Bars always wait for it
   - `readouts()`, `record()` and `table.columns`: the numbers on screen and in the results table
   - Optional extras (`runLabels`, `clock()`, `settled()`, `stepSize`, `beforeRun()`, `onParam()`, `views`) are listed in the same comment. A graph tab can have `showIf(e)` so it only shows for one view
4. Add a worksheet block with the same `id` to section 3b. The self-test reports any part that is missing.
5. Add checks for the new physics to `runSelfTest()` (section 5).

## Checking the physics

Open the file with `#selftest` on the end of the address:

```
file:///C:/Users/tbwaz/Documents/Physics%20sim/physics-demos/physics-demos.html#selftest
```

This runs 224 checks. 192 of them check the simulations against the equations, including:
- E = mcΔθ
- Newton's law of cooling
- R = ρL ⁄ A and V = IR, with and without the rheostat (the rheostat changes the current, not the measured resistance)
- v = fλ
- conservation of momentum (elastic and inelastic)
- F = BIl
- M = Fd
- p = hρg
- efficiency
- energy stores: after release the total stays constant (Ideal, Realistic and with bounce); at the floor kinetic is zero and all of m g h is thermal; the speed is √(2gh)
- LDR and thermistor: V₁ + V₂ = supply p.d., and the readings move in the right directions
- critical angle: glass (n = 1.50) gives 41.8°, water 48.8°; above it there is no refracted ray
- depth and wave speed: runs the experiment at 5, 10 and 20 mm and checks the recorded time, the table speed (distance ÷ time) and that deeper is faster
- echo: a wall at 17 m gives an echo 0.1 s after the clap at 340 m/s; 85 m gives 0.50 s and 340 m/s; at 16 m the warning shows and no reading is recorded
- motion: the 30-second journeys and the smooth speed-up
- every equation from the earlier experiments

Seven check the required practical and Demonstration labels (25 experiments, 12 required practical tiles, 13 demonstrations, practicals 1 to 10 each covered). The other 25 check that every experiment has complete worksheet text, with a blank in every equation line and in the worked example.

At the time of writing, all 224 pass in Edge and Chrome.

## Notes

- The results table lasts until the page is closed or refreshed. Use Copy or Download CSV to keep readings.
- **Tested in Chrome and Edge** (run automatically, from the file with no network requests). The layout checks used the light theme; the new diagrams were also checked by eye in the dark theme.
  - **One screen:** every experiment, in every Compare, Ideal/Realistic, view and drop-down setting, fits without scrolling, in normal and full screen mode, at:
    - 1366×768 (laptop, full screen)
    - 1366×657 (laptop, with the browser toolbars showing)
    - 1920×1080 (projector, full screen)
  - **Full screen mode:** every run button, slider, drop-down and switch stays on screen at all three sizes. The experiment carries on unchanged when you enter and leave full screen, and Esc brings the graph back.
  - **Worksheets:** the worksheets and answer keys for the new and changed experiments were printed to PDF and checked for cut-off sections and page counts.
- **Small diagrams on a laptop window.** On a 1366×768 laptop with the browser toolbars showing, the experiments with the most controls get a smaller diagram. Forces and acceleration with Compare and Realistic both on is the smallest, at about 180 pixels high, and its labels get crowded. Press **⛶ Full screen**: the diagram grows to about 270 pixels on the same screen.
- **Bigger text.** At the normal text size nothing scrolls. If you make the text much bigger with **A+**, the left or middle column may scroll so that no control is ever cut off.
- **Firefox** has not been tested, because it isn't installed on the test computer. The app uses only standard browser features, so it should work.

## The biology app

All graphs and timings are **simplified models, not measured data**; each experiment says so on screen. Each required practical shows its practical number and **Tier: to confirm against AQA 8461**. Each **Demonstration** shows "Demonstration" and "Not an AQA required practical", and the note "Values are made up to show the method. They are not measured data.".

| # | Topic | Experiment | Label on screen | What you can change |
|---|---|---|---|---|
| 1 | Cell biology | **Microscopy: looking at cells** | Required practical 1 | Onion or cheek slide, ×40 / ×100 / ×400, mm ↔ µm converter |
| 2 | Cell biology | **Microbiology: antiseptic and bacteria** | Required practical 2 · Biology only | Antiseptic concentration 0–100 % |
| 3 | Cell biology | **Osmosis in potato cylinders** | Required practical 3 | Sucrose 0.0–1.0 mol/dm³ |
| 4 | Organisation | **Food tests** | Required practical 4 | Food in each of four tubes, reagent, water bath on or off |
| 5 | Organisation | **Enzymes: amylase and pH** | Required practical 5 | pH 3–11 |
| 6 | Organisation | **Enzyme activity and temperature** | Demonstration | Temperature 0–80 °C, Cool down |
| 7 | Bioenergetics | **Photosynthesis and light intensity** | Required practical 6 | Lamp distance, lights off |
| 8 | Homeostasis and response | **Reaction time: ruler drop** | Required practical 7 | Factor, condition, **Drop ruler**, distance converter |
| 9 | Homeostasis and response | **Plant responses: light and gravity** | Required practical 8 · Biology only | Days 0–5, direction of light, auxin overlay |
| 10 | Ecology | **Field investigations: quadrats and transects** | Required practical 9 | Quadrat position, random coordinates, new field, transect |
| 11 | Ecology | **Decay: lipase and milk** | Required practical 10 · Biology only | Temperature 0–70 °C |
| 12 | Inheritance, variation and evolution | **Monohybrid cross** (new) | Demonstration | Parent genotypes (TT, Tt, tt), 4–200 offspring, **Another set of random offspring**. Punnett square, then random offspring, expected against observed ratio |
| 13 | Inheritance, variation and evolution | **Natural selection** (new) | Demonstration | Predator strength 0–100 %, green leaves or brown soil. 60 beetles over 12 generations |
| 14 | Ecology | **Predator–prey cycles** (new) | Demonstration | Prey birth rate, predator death rate, predator response time (lag). Two linked graphs |
| 15 | Homeostasis and response | **Blood glucose, insulin and glucagon** (new) | Demonstration | Meal size 0–100 g, healthy pancreas or type 1 diabetes. Two graph tabs: glucose, and the hormones |
| 16 | Cell biology | **Mitosis** (new) | Demonstration | 4, 6 or 8 chromosomes; **Jump to a stage**. Interphase, prophase, metaphase, anaphase, telophase |

The number in the first column is the order in this table, not the practical number. Home-screen tiles now show the practical number (or Demonstration) instead of a position. The five new demonstrations sit under their topic after the required practicals; there is a new topic heading, **Inheritance, variation and evolution**.

**The five new demonstrations** each have a diagram, a slider, a graph, the Key idea, Common mistake, Assumptions and Data table panels, full screen mode, graph reveal and a worksheet (3 pages, 4 with every add-on). The misconception each one targets:

- *Monohybrid cross:* that a family must match the Punnett square exactly. A set of random offspring (20 by default) is shown beside the expected ratio, and **Another set** gives a different set. More offspring get closer.
- *Natural selection:* that individuals change colour or adapt. The stage chips show Population, Birds eat, Survivors, Offspring; the offspring have the same colour as their parents.
- *Predator–prey cycles:* that predators and prey fall at the same time. The predator peak is measured against the prey peak (lag, in years). The graph reveal shows the smooth curves and the two peaks.
- *Blood glucose:* that insulin raises glucose. Insulin lowers it and glucagon raises it; the type 1 setting makes no insulin.
- *Mitosis:* that chromosomes only exist during division. They are drawn as thin threads in interphase and coil up in prophase.

These demonstrations are not required practicals. Check the specification content they relate to (for example type 1 diabetes, the Punnett square, mitosis) against your scheme of work.

Things worth knowing before a lesson:

- **Microscopy and field investigations** have no run button: nothing happens over time.
- **Food tests:** press **Add reagent and test**. Benedict's only changes with **Water bath: Heat at 80 °C**. Choosing heat with ethanol shows a warning instead. The graph is a results chart that fills as you record; **Show all results** reveals the whole chart.
- **Reaction time:** each drop gives a different catch distance. **Drop 5 times and record all** builds up a set quickly.
- **Field investigations:** population is estimated from the **number** of daisies (mean per m² × 300 m²). Percentage cover is shown alongside, but cover alone cannot give a number of plants. The true count stays hidden until **Show: True count** or **Show true count** on the graph.
- **Worksheets** for the new experiments include a short safety box. It is a reminder only, not a risk assessment.
- The food tests worksheet has an **observation area** (four test tubes to draw) where other worksheets have graph paper.

**Model values (also in each ≈ Assumptions panel).** Cell sizes 250 µm (onion) and 60 µm (cheek). Clear zones about 13.5, 18 and 22 mm at 25, 50 and 100 %. Amylase optimum pH 7 (60 s). Enzyme temperature optimum about 37 °C. Lipase optimum about 44 °C (about 91 s). Osmosis isotonic point 0.28 mol/dm³. Reaction time, plant growth and field numbers are invented to show the method.

**Self-test:** add `#selftest` to the address of `biology-demos.html` (159 checks).

**Editing:** same layout as the other apps (`3. EXPERIMENTS`, `3b. WORKSHEET TEXT`). Equations are in `Bio`; constants are `MICRO`, `ANTI`, `FOODS`, `REAGENTS`, `PHEXP`, `ENZYME`, `OSMOSIS`, `PHOTO`, `REACT`, `PLANT`, `FIELD`, `MILK`, `CROSS_COL`, `SEL`, `PP`, `GLU`, `MIT`.

### Biology items still to confirm against AQA 8461

**Practical numbers.** The numbers 1–10, and "Biology only" for 2, 8 and 10, match [AQA's practical assessment page](https://www.aqa.org.uk/subjects/science/gcse/biology-8461/specification/practical-assessment) as read on 8 December 2026. Check them against the specification version you teach.

**Tiers.** All 10 required practicals still say "to confirm". The only Higher tier marking AQA's page shows among the required practicals is the inverse square law in practical 6.

**Variables** printed on the worksheets, for checking:

| Practical | Independent | Dependent | Check |
|---|---|---|---|
| 1 Microscopy | magnification | image size | AQA's task is observing and drawing cells with a scale; it is not really a variables investigation |
| 2 Microbiology | antiseptic concentration | clear zone diameter (and area) | The handbook compares **different antiseptics**, not concentrations of one |
| 3 Osmosis | sucrose concentration | percentage change in mass | The handbook also measures length |
| 4 Food tests | food and reagent | colour or appearance | Qualitative; no real independent variable |
| 5 Amylase and pH | pH | time to digest starch, then rate | The handbook samples every 10 s (used here); AQA's web page says every 30 s |
| 6 Photosynthesis | lamp distance | bubbles per minute | |
| 7 Reaction time | the chosen factor | catch distance, then time | Factors offered: practice, hand, distraction |
| 8 Plant responses | direction of light or gravity | angle turned and height | The handbook method compares **light intensities** and measures height |
| 9 Field investigations | distance from a tree (transect) | daisies per m² | The handbook allows 25 cm or 50 cm quadrats; the app uses 1 m² |
| 10 Decay | temperature | time for pink to go, then rate | The handbook uses **cresol red** (purple to yellow), not phenolphthalein |
| Demonstration | temperature | time to digest starch, then rate | Not a required practical |

Also check the topic headings and which topic each practical sits under.

### Biology testing

Run automatically from the files in **Edge and Chrome**: self-test (159 checks), every control variant of the five new demonstrations (87 cases, no errors) and of the original experiments one at a time (the automated variant test for the reaction-time experiment timed out and gave no result; its page, layout, worksheet and self-test checks passed, but its control variants were not run automatically), all 16 experiments at viewport sizes of 1366×657, 1366×768 and 1920×1080 (normal and full screen) with no scrolling, the home-screen toggle (16 tiles off, 10 on, count text, kept across a re-render and in the same tab), graph reveal on each new demonstration, worksheet and answer key page layout (3 pages by default, 4 with every add-on, key 1 or 2) and the landing page counts. The worksheets of the five new demonstrations were saved to PDF in Edge with the same page counts. Firefox was tested in an earlier round but **not** after this update.

**Not tested:** printing on paper or through a real print window (Edge and Chrome were saved to PDF with matching page counts; Firefox's print output was not produced), an interactive whiteboard or touch screen, enlarged text (A+), and GitHub Pages.

## The chemistry app

Covers all **8 AQA GCSE Chemistry (8462) required practicals**, which Combined Science Trilogy students also use for the ones marked "Combined Science and Chemistry", plus **5 demonstrations** (below). All graphs and timings are **simplified models, not measured data and not AQA results**; each experiment says so on screen. Every experiment also shows a scope label, the text "Tier: to confirm against AQA 8462", the note "Values are made up to show the method. They are not measured data." (also printed on every worksheet and answer key), and a safety box (follow the school's risk assessment and CLEAPSS guidance).

| RP | Scope | Experiment | What you can change |
|---|---|---|---|
| RP1 | Combined Science and Chemistry | **Making salts** (copper sulfate) | Slider for % of water lost (20–100); stages heat, filter, evaporate, crystallise. Warns against evaporating to dryness |
| RP2 | Chemistry only | **Neutralisation by titration** | Rough or accurate run, indicator (methyl orange / phenolphthalein), acid concentration; Record titres; mean of concordant titres; c = n ÷ V worked example |
| RP3 | Combined Science and Chemistry | **Electrolysis of aqueous solutions** | Copper sulfate, sodium chloride, dilute sulfuric acid; supply p.d. |
| RP4 | Combined Science and Chemistry | **Temperature changes** | Neutralisation, magnesium + acid, dissolving ammonium nitrate, citric acid + sodium hydrogencarbonate; q = m c Δθ (approximate) |
| RP5 | Combined Science and Chemistry | **Rates of reaction** | **Method** drop-down: colour change (disappearing cross) or gas volume (syringe); concentration, mass, temperature, **Repeat** |
| RP6 | Combined Science and Chemistry | **Chromatography** | Solvent, pencil or ink baseline, solvent level above or below the baseline; Rf table |
| RP7 | Chemistry only | **Identifying ions** | Choose one of 9 unknown compounds; flame, carbonate, sulfate, halide tests (and a NaOH test labelled "Extension, not in the required practical"); candidate list narrows |
| RP8 | Combined Science and Chemistry | **Water purification** | Source water; **Distillation** and **Treatment** (filter, chlorinate) views |

### The five demonstrations

Each is labelled **Demonstration** and **Not an AQA required practical**, with the note "Values are made up to show the method. They are not measured data.". Each has a diagram, a slider, a graph, the sidebar panels, full screen mode, graph reveal and a worksheet with a teacher answer key. The home screen groups them under their topic. Three topic headings (Atomic structure and the periodic table, Bonding and structure, Quantitative chemistry) are new and have no required practical, so with the toggle on they say "No required practicals in this topic.".

| Topic | Demonstration | What you can change | Misconception covered |
|---|---|---|---|
| Quantitative chemistry | **Conservation of mass** | Sealed or open flask; mass of marble chips 0.5–2 g | Mass is lost when a gas escapes in an open flask |
| Bonding and structure | **Ionic bonding** | Atoms view (four stages: atoms, electron transfer, ions form, attraction) or lattice view with 2–8 ions along each edge | Sodium chloride is made of NaCl molecules |
| Atomic structure and the periodic table | **Group 1 metals with water** | Lithium, sodium, potassium (and copper for comparison); mass of the metal 0.05–0.2 g; clear earlier curves | All metals react with water in the same way |
| Rates of reaction | **Reversible reactions and equilibrium** (**Higher tier**) | Water bath temperature 5–80 °C (cobalt chloride); **Back to 20 °C start** | At equilibrium the reaction has stopped, or the amounts are equal |
| Using resources | **Rusting** | Four tubes (air and water, salt water, dry air, no air); salt 0–10 g per 100 cm³ | Iron rusts in air alone |

The equilibrium demonstration carries the **Higher tier** label (tile, header and worksheet), the same label as the other Higher tier content. Copper is in the Group 1 demonstration only as a comparison with a metal that does not react.

### The eight required practicals

- **RP1:** crystals form only after enough water is lost and the solution is cooled. Misconception covered: do not evaporate to dryness.
- **RP2:** the rough titre is not in the mean; the titre is not the volume in the flask. Concordant means within 0.10 cm³.
- **RP5:** the drop-down switches between the two methods (the URL hash changes). Rate = 1 ÷ time for the cross.
- **RP6:** Rf = distance moved by spot ÷ distance moved by solvent, measured to the nearest mm. Baseline in ink or covered by solvent gives a poor result.
- **RP7:** Li crimson, Na yellow, K lilac, Ca orange-red, Cu green. Carbonate: dilute HCl then limewater. Sulfate: dilute HCl then BaCl₂. Halides: dilute nitric acid then AgNO₃. Flame colour alone does not prove the ion, and not every metal gives a flame colour.
- **RP8:** distillation, residue test, then filtration and chlorination as a separate stage. Distilled water is not tap water; filtering does not remove dissolved salts.
- **Worksheets** for every experiment: practical number, title, tier placeholder, aim, method, variables table, results table, graph area, assumptions, safety box, plus optional add-ons (key idea, mistake question, worked example, predict, evaluation, graph reading) and a teacher answer key.

### Labels: Higher tier and extension

These appear on screen and on the worksheet, next to the content they apply to. The core content is still shown; only the labelled parts are Higher tier.

| Label | Where |
|---|---|
| Higher tier | RP2: n = c × V and c = n ÷ V, the worked calculation, the concentration readout and the worksheet equation and worked example. RP5 syringe: the initial-rate tangent (Show: button, graph note, table column, readout) and the 24 dm³/mol gas volume (assumption). RP3: half-equations (Show: button, diagram labels, worksheet blanks and worked example) and the 24 dm³/mol hydrogen volume (readout, graph axis). RP7: ionic equations in the Equations panel |
| Extension, not in the required practical | RP7 sodium hydroxide test: the test drop-down, diagram label, reference chart, key idea, results table, assumptions and the worksheet method step |

The label text is set by the constants `HT` and `EXT`, and the model note by `MODEL_NOTE_LONG`, near the top of the script. Worksheet items can carry a label with `tag: HT` (on a worked example, a graph question or the equation section) or a third value in an equation line.

**Self-test:** add `#selftest` to the address of `chemistry-demos.html` (234 checks). **Editing:** same layout as the other apps; constants include `CROSS`, `GAS`, `ELEC`, `ELECTROLYTES`, `REACTIONS`, `TEMP`, `SALT`, `TITR`, `INDICATORS`, `CHROM`, `DYES`, `SOLVENTS`, `FLAME`, `COMPOUNDS`, `ION_TESTS`, `WATER`, `SOURCES`. Text constants `TIER_TEXT`, `SCOPE_BOTH`, `SCOPE_CHEM` and `MODEL_NOTE` set the on-screen labels.

### Chemistry items still to confirm against AQA 8462

Tiers are all placeholders ("to confirm"). Check practical titles, numbering and variables against the specification.

| RP | Title used | Tier | Variables and content to check |
|---|---|---|---|
| RP1 | Making salts | to confirm | Starts from dilute sulfuric acid plus excess copper oxide; yield figures are invented for the model |
| RP2 | Neutralisation by titration | to confirm | Mole calculations are labelled Higher tier; the indicators used |
| RP3 | Electrolysis of aqueous solutions | to confirm | Which solutions the practical uses (copper sulfate, sodium chloride, dilute sulfuric acid are offered) |
| RP4 | Temperature changes | to confirm | q = m c Δθ may not be required; values approximate |
| RP5 | Rates of reaction (colour change, gas volume) | to confirm | 24 dm³/mol gas volume and tangents are labelled Higher tier; concentration/temperature/mass as variables |
| RP6 | Chromatography | to confirm | Rf values and dyes are invented for the model |
| RP7 | Identifying ions | to confirm | NaOH precipitate test is labelled as an extension; ionic equations are labelled Higher tier |
| RP8 | Water purification | to confirm | pH testing is not modelled; source-water values invented |

Also check that Combined Science Trilogy (8464) practical numbering matches 8462, and the topic headings (Chemical changes, Energy changes, Rates of reaction, Chemical analysis, Using resources).

### Chemistry testing

Tested in Chrome and Edge (headless, from the files): self-test (234 checks), every control variant (324 cases, no errors), all 14 experiment pages (13 tiles; RP5 has two methods) at 1366×657, 1366×768 and 1920×969 (normal and full screen) with no scrolling, graph reveal, the RP5 method drop-down, Esc from full screen, worksheet page counts (3 by default, 4 with every add-on, key 1–2, matching saved PDFs) and the landing page showing 8 required practicals out of 13 experiments, the home-screen toggle (13 tiles off, 8 on) and the same counts for the physics (25 off, 12 on, 10 practicals) and biology apps. The five new demonstrations' worksheets also print as 3 pages (4 with every add-on). Numbers checked: c = n ÷ V, Rf, rate = 1 ÷ time, q = m c Δθ. After the label changes the worksheets still print to PDF as 3 pages (4 with every add-on) in both browsers, and the file has no links to other sites, so it works offline.

**Not tested:** **Firefox** (not installed here), printing on paper, a touch screen or whiteboard. Some answer-key pages report a few pixels of hidden overflow; the same was true of the original file and nothing is cut off.

# camshape changelog

The newest version is at the top. Full notes are on the
[Releases](https://github.com/Anginkuat/camshape-releases/releases) page.

## 0.4.6 (January 1, 2027)

Cuts are made the same way as in 0.4.5, so jobs you exported from it are fine. Updating from 0.4.4 or
older? Export your 3D jobs again before you cut them (see 0.4.5 below).

- **3MF files from Onshape** open. 0.4.5 said they were damaged when they weren't.
- **Your open job and license** are saved to files on your computer right away, so a crash is much less
  likely to lose them. Very big jobs are kept too, and camshape says so if it can't save something.
- **Questions before you lose something:** camshape asks before it starts a new project, removes a machine
  or turns off Pro. 0.4.5 was meant to ask, but the question never showed and it went ahead.
- **A clearer 3D view:** a solid part with crisp edges, a faint box for the stock, red toolpaths and blue
  picked outlines. While the simulation runs, the stock is solid. The Classic style keeps its own colors.
- **Going back to 0.4.5?** Save your project and turn off Pro first, under Settings, License. 0.4.5 starts
  without your open job and with Pro off.

## 0.4.5 (December 27, 2026)

If you cut 3D jobs, please update, then export them again before you cut: programs saved from 0.4.4
still have the problems below. Air cut every new job first.

- **Safety, 3D cuts:** a 3D finish with no roughing before it could move into solid stock at full speed,
  and 3D cuts could cut away the tabs that hold your part. Both are fixed. The finish still cuts the
  whole depth in one go, so add a 3D rough first.
- **Safety, names:** some letters in names, like × or Ä, could act as commands on grblHAL. Names are now
  written into programs in plain letters.
- **Pieces too close together for the bit** stay joined instead of being cut into, and a warning says
  which ones and what size of bit would fit.
- **How close to your model** (new) shows how far the finished cut will be from your part, on average and
  over 95% of the surface. A warning says when a smaller ball end mill would get noticeably closer.
- **3MF files** open. Rough STL files are tidied up, and parts drawn slightly out of level are turned to
  sit flat.
- **More kinds of laser:** blue diode, infrared diode, CO2 and fiber, run by grblHAL or grbl 1.1. CO2,
  fiber and grbl 1.1 lasers haven't been tested on a real machine yet.
- **Damaged project files:** unsafe heights are corrected, and the freezes we found are fixed.
- **Speed and acceleration tests** run on the newest grblHAL. Save them again if yours are older.
- **camshape Pro:** license keys go under Settings, License. Everything stays free until January 12, 2027.
  Until then, a note tells you when a job will need Pro to export.
- **The license agreement** is now version 2. Read it here in [EULA.md](EULA.md), or in camshape under
  Settings, About.

## 0.4.4 (December 22, 2026)

There was no public 0.4.3. Some changes affect the programs camshape makes, 3D cuts most of all, so
air cut a job again even if an older version cut it well.

- **Shape it** picks bits that reach: the biggest flat end mill that fits for the Cut out, and a longer
  bit for deep pockets. Counterbored holes and slots are cut, parts with rounded top edges no longer
  get a Cut out round the top face, and it tells you when it leaves something uncut.
- **3D rough / finish** stays near your part or inside the outlines you pick, no longer nicks the top
  edge of upright walls, and cuts rounded outside edges down to the bottom.
- **SVG files** come in the way your browser shows them. Outlines with a tiny gap count as closed, and a
  line drawn twice is cut once.
- **Damaged files** (STL, and STEP with no solid part) now tell you what's wrong, and big DXF drawings
  open faster.
- **Simulation:** smoother walls, quicker playback, and stock that's easier to see.

## 0.4.2 (December 20, 2026)

The first public version, for beta testers.

- **A new look**, light or dark, and **Shape it** (once called Make it) as the main button.
- **Drag your part** around the stock in the 3D view, and **add a machine** with a short setup.
- **Lasers:** automatic power and speed, a safety rating for each material, saved settings, air assist,
  framing and dry run files, bridges, and pictures you can see and drag.
- **Dogbone and T-bone corners** in one click when a round bit would round off an inside corner.
- **Updates itself**, and **Report a problem** saves a file you can send us.

## 0.3.2 (December 11, 2026)

- **Form carve:** carve with any bit shape. A round nose bit cuts a rounded channel, and an ogee
  or classical bit makes the decorative groove on a cabinet door or shapes a part's edge.
- **Bull nose and form bits** in the tool library. Pick a shape (Roman ogee, ogee, classical,
  cove, round nose) and type the sizes off the packaging, or enter your own profile.
- **Read a bit from a file:** a side drawing (DXF) or the bit maker's 3D model (STEP, STL) fills
  in its shape and sizes, and from a 3D model its flute length, number of flutes and whether
  it's upcut, downcut or compression.
- **STL files** open like STEP parts.
- **View controls like your CAD program:** Onshape's by default, or SolidWorks, Fusion or
  Blender, under **Settings**.
- **Undo and redo**, and **drag operations** to change the order they run in.
- **More controllers:** FluidNC, Carbide Motion, Mach3/Mach4, LinuxCNC, Masso and
  Onefinity/Buildbotics.
- **Adaptive profiles** for cutting parts out of solid stock, and **waterline** 3D finishing.
- **Click to place tabs**, several Onshape parts laid out on one sheet, and **Save & open in
  sender** to send the G-code straight to UGS, gSender or ioSender.
- Opening a project keeps your own machines and tools, and matches the project's bits to yours.
- Profiles with Ramp on no longer go round the part twice at every depth (about half the
  cutting for a cut-out).


Earlier versions were private test builds.

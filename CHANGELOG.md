# camshape changelog

The newest version is at the top. Full notes are on the
[Releases](https://github.com/Anginkuat/camshape-releases/releases) page.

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

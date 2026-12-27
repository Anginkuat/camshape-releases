<p align="center"><img src="images/camshape-mark.svg" alt="camshape logo" width="96"></p>

# camshape

**Simple, beginner-friendly CAM for CNC routers and lasers.** Open a part from Onshape or a
STEP, STL, 3MF, DXF or SVG file, press **✨ Shape it**, watch the simulation, and export G-code
your machine can run.

[**Download**](https://github.com/Anginkuat/camshape-releases/releases/latest) ·
[Website](https://camshape.app) ·
[Instagram](https://www.instagram.com/camshape.app/) ·
Questions and bug reports: [support@camshape.app](mailto:support@camshape.app)

![camshape with the sample part: toolpaths for holes, pockets and the cut-out](images/main.jpg)

camshape is for people who want to make parts, not learn a CAM package. It explains every
decision in plain words, checks the job before you export it, and walks you through setting up
the machine. Your jobs stay on your own computer: there's no account to make.

> **Early access (0.4.5).** camshape is free while it's in early access. Its **grblHAL** and
> **grbl 1.1 router**, **Laguna SmartShop** and **diode laser** outputs have run on real machines. The other
> controller outputs haven't run on a machine yet.
> **Always air cut a new job first** (see [Safety](#safety)).

---

## Early access and Pro

- **Early access is free**, from December 22, 2026, with every update as it comes out.
- **Pro goes on sale on January 12, 2027**, on up to **3 computers**:
  - **Monthly:** $14.99 a month, after a **free one-month trial**. Cancel any time.
  - **Yearly:** $129 a year, after a **free one-month trial**. Cancel any time.
  - **Lifetime:** $399 once, with future Pro updates.
- **Early adopters:** from January 12 to April 12, 2027, Pro's first three months, a
  **lifetime license is 50% off** ($199).
- **Beta testers** get **Pro free for life**, with every update, on up to **3 computers**. Beta
  testers are invited by email. Want to be one? Email
  [support@camshape.app](mailto:support@camshape.app) and tell us about your machine.

Prices, refunds and terms: [camshape.app](https://camshape.app/#pricing).

**What needs Pro:** exporting G-code from a job that uses adaptive clearing, 3D carving, V-carving with
an end mill clearing the floor, inlays, form carving, nesting, two-sided jobs, or automatic tool
changes (jobs with 2 or more bits). You can still open, change, simulate and save those jobs without
it, and safety checks never need Pro. Pro needs the internet now and then to check the license.

---

## Quick start

1. [Download and install camshape](#download-and-install).
2. Click **Open file…** (or **From Onshape…**) and pick your part.
3. Under **Setup**, pick your machine and material, and enter the stock size you measured.
4. Press **✨ Shape it**. camshape plans every cut and tells you why.
5. Press **Simulate** and watch the job, then **Export G-code**, and **air cut it first**.

---

## Download and install

Download the installer for your computer from the
[**Releases**](https://github.com/Anginkuat/camshape-releases/releases/latest) page.

The installers aren't code-signed by Microsoft or Apple yet (that comes after Pro goes on
sale), so your computer warns you the first time. Here's how to get past it.

### Windows

1. Download the file ending in `_x64-setup.exe`.
2. Run it and accept the license agreement. If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**.

### Mac (Apple Silicon and Intel)

1. Download the file ending in `_universal.dmg`, open it, and drag **camshape** into
   **Applications**.
2. Open camshape once. macOS refuses and shows a message: close it.
3. Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
   (On macOS 14 and older you can instead right-click camshape and choose **Open**.)

After the first launch it opens normally.

### System requirements

| | |
|---|---|
| **Windows** | Windows 10 (April 2018 update or later) or Windows 11, 64-bit (x64) |
| **Mac** | macOS 11 Big Sur or later, Apple Silicon or Intel |
| **Graphics** | 3D graphics with WebGL 2, which almost every computer from the last ten years has |

### Updates

camshape tells you when a new version is ready and installs it for you: **Update ready**
appears at the top of the window. Every update is signed, and camshape installs it only if the
signature checks out. You can turn this off, or check by hand, under **Settings → Updates**.

---

## Internet use, and working offline

camshape works without the internet. Your jobs, parts and settings stay on your computer, and it
never sends a job anywhere by itself. It only goes online for these things, and you can avoid
each one:

| What | When it goes online | To stay fully offline | What you give up |
|---|---|---|---|
| **Update check** | Each time camshape starts, it asks GitHub for the latest version number. Nothing about your jobs is sent; GitHub sees your internet address, as with any website. | **Settings → Updates**, untick **Look for updates when camshape starts**. | You won't hear about new versions or fixes. Download them yourself from the [Releases](https://github.com/Anginkuat/camshape-releases/releases/latest) page. |
| **Onshape import** | Only when you click **From Onshape…** or **Refresh from Onshape**. It talks only to Onshape, using your own API key. | Don't use **From Onshape…**. | No live link to Onshape. Export a STEP file from Onshape and open that instead. |
| **Pro license check** | Only if you turn on Pro, or ask for a lost key or the billing link. It sends your license key, a random number made for this computer, and whether it's a Mac or Windows PC; for a lost key, the email address you type. | Use the free version. Pro also works offline between checks, for up to 30 days (up to 90 days with lifetime, once that computer has been on your license for 30 days). | Exporting jobs that use Pro features. |

**Report a problem** saves a file on your computer; it doesn't send anything.

---

## What's new in 0.4.5

If you cut 3D jobs, please update, then **export them again** before you cut: programs saved from
0.4.4 still have the old problems.

- **Safer 3D cuts:** a 3D finish with no roughing before it no longer moves into solid stock at full
  speed, and 3D cuts leave the tabs that hold your part.
- **How close to your model** shows how far the finished cut will be from your part, and tells you if
  a smaller ball end mill would get noticeably closer.
- **3MF files** open, and rough STL files are tidied up.
- **More kinds of laser:** blue diode, infrared diode, CO2 and fiber, run by grblHAL or grbl 1.1.
- **Pieces too close together for the bit**, like letters, stay joined instead of being cut into, and
  a warning says which bit would fit.
- **License keys** for camshape Pro go under **Settings → License**. Everything stays free until
  January 12, 2027.

All the changes, and earlier versions: [CHANGELOG.md](CHANGELOG.md). What still needs work:
[known issues](https://camshape.app/known-issues/).

---

## What it does

### From part to G-code in a few clicks

1. **Open a part.** STEP, STL, 3MF, DXF or SVG, or paste an Onshape Part Studio link. camshape works
   out which face goes down on the bed, and every flat face of a 3D part becomes an outline you
   can click.
2. **Set up the stock.** Machine, material, stock size, where the part sits in it, and where
   zero is.
3. **Press ✨ Shape it.** camshape plans the whole job, with a reason for every step: holes and
   pockets first, the cut-out last with tabs so the part stays put, and advice on holding the
   stock down.
4. **Simulate.** Watch the bit carve the stock, at real speed or up to 1000× faster, with a run
   time worked out from your machine's own speed and acceleration settings.
5. **Export G-code.** camshape checks the job and blocks the problems it can detect, with the reason.
   It can't catch everything, so check the simulation and air cut a new job first.

![Your job plan: every operation with a plain-English reason](images/plan.jpg)

### Router operations

| Operation | What it's for |
|---|---|
| **Profile** | Cutting along outlines. The bit automatically stays on the waste side of every edge and hole, with tabs on flat edges. Adaptive clearing cuts parts out of solid stock in deep passes without burying the bit. |
| **Pocket** | Clearing an area down to a depth, with adaptive clearing for gentler cuts. |
| **Drill / bore** | Holes, drilled or spiralled out with an end mill when there's no drill that size. |
| **Facing** | Flattening the top of the stock, or your spoilboard. |
| **Chamfer** | Bevelling edges with a V-bit. |
| **V-carve** | Lettering and shapes: one V-groove along a line (Outline), or the whole shape carved with sharp corners (Fill). |
| **Form carve** | Carving with any bit shape: a groove along a line or a set distance in from it (a round channel, or an ogee groove on a cabinet door), shaping a part's edge like a router table, or filling lettering with a round nose bit. A side view shows the cut your bit makes. |
| **V-bit inlay** | A matching pocket and plug that fit together. |
| **3D rough / finish** | Shaped surfaces, roughed with an end mill and finished with a ball-nose bit in parallel lines, waterline loops round steep walls, or both. Shows how close the finished cut will be to your model. |

You can also cut **two-sided** jobs (with dowel holes to line the sides up), **nest** several
copies on a sheet, place tabs by clicking, probe Z with a **touch plate**, and split
manual-tool-change jobs into one file per tool. Operations can be dragged into the order you want
them cut, and every change can be undone.

The tool library has end mills, V-bits, ball and bull nose bits and form bits (Roman ogee, ogee,
classical, cove, round nose). camshape can read a bit's shape from the maker's drawing (DXF) or
3D model (STEP, STL).

### Laser

Cut or score along lines, fill-engrave shapes, and engrave pictures. Power scales with speed
(`M4`), so corners burn less where the laser slows down.

- **Automatic power, speed and passes** from your laser (blue or infrared diode, CO2 or fiber, its
  power, dot size and air assist), the material and its thickness.
- **Pick the material** and camshape blocks the ones it knows are dangerous to laser, such as PVC,
  vinyl, ABS and fibreglass. It only knows what you pick, so be sure what yours is. It also tells you
  what your laser can't do (clear acrylic on a diode, cutting metal).
- **Save your settings** per material and thickness, straight from the power and speed grid, so
  new cuts start with what worked.
- **Bridges** hold parts in the sheet, outlines start at a corner, and holes are cut before parts.
- **Cleaner engraving:** overscan, scan offset, crosshatch, and an outline round the fill.
- **Air assist** switched by the program (M7/M8), fire-risk warnings, a framing file to check where
  the job lands, and a laser-off dry run.

### Watch it before you cut it

![Simulation: the bit cutting the stock partway through the job](images/simulate.jpg)

The simulation carves a model of your stock so you can see exactly what will be left. The run
time estimate uses your controller's real limits: on the author's grblHAL router it came within
1% of the stopwatch.

The 3D view moves like Onshape's by default: right drag rotates, middle drag pans, and the wheel
zooms toward the pointer. If your hands know another program, pick SolidWorks, Fusion, Blender
or camshape's original controls under **Settings** (the gear at the top).

### Safety checks

- **Export is blocked** if a profile, pocket, drill or 3D cut would go into the finished part (this
  needs a 3D model), if a cut goes too deep into the spoilboard, or if two tools share a tool number.
  If you chose to cut inside the part, or flipped an outline, a cut into the part gives a warning instead.
- **Warnings** for speeds and feeds outside your machine's limits must be ticked off before you
  can export.
- Speeds and feeds are suggested for each tool, material and machine, and the **How did it
  cut?** buttons (Clean, Chatter, Burning, Fuzzy edges…) adjust them for next time.

### At the machine

**Machine checklist** walks you through the job step by step: getting and measuring the stock,
holding it down, loading each bit, setting zero, the air cut, and each tool change. **Setup
sheet** prints the same information on one page.

![Machine checklist: step by step at the machine](images/checklist.jpg)

### Calibrate your machine

**Calibrate…** has small test programs that make your parts come out the right size:

- **Bit width test** and **Size check (X and Y)**: cut a slot and a square, measure them, and
  camshape corrects for it.
- **Top speed test** and **Acceleration test** (grblHAL routers): run an axis in the air, faster
  and faster, to find how fast your machine goes before it skips steps.
- **Power and speed grid**, **Kerf test** and **Scan offset test** for the laser.

You can also paste your controller's `$$` settings (from gSender, UGS or ioSender) into
**Machines…**, so camshape knows its real speeds, acceleration and travel.

![Calibrate: the top speed test](images/calibrate.jpg)

---

## Supported machines

| Machine | Output | Run on a real machine? |
|---|---|---|
| **grblHAL routers** | mm, `.nc` files, arcs (`G2`/`G3`), tool changes with `T# M6` or a pause, optional touch-plate probing | **Yes:** air cuts and a clean real cut |
| **Laguna SmartShop BR-ATC** (automatic tool changer) | inch `.prg` files, matching Vectric's *Laguna SmartShop BR ATC (inch)* post line for line | **Yes:** an air cut and a real cut |
| **Lasers on grblHAL:** blue and infrared diode, CO2 and fiber | mm, `M4` dynamic power, no Z moves (turn on laser mode, `$32=1`) | **Yes** on a diode laser. Not yet on CO2 or fiber |
| **Lasers on grbl 1.1** | The same, but it can't switch air assist with `M7` | Not yet |
| **grbl 1.1 routers** (3018 machines, older Shapeoko and X-Carve) | mm, `.nc` files, with a pause to change bits by hand | **Yes:** an air cut and a clean real cut on a FoxAlien 3020 |
| **Other router controllers:** FluidNC, Carbide Motion (Shapeoko, Nomad), Mach3/Mach4 (`.tap`), LinuxCNC (`.ngc`), Masso, Onefinity/Buildbotics | Under **Machines… → Post processor**. Checked against each maker's documentation. | Not yet |

Lasers with other controllers, such as Ruida cabinet lasers and most galvo fiber markers, can't use
camshape's files.

If you run one of the "Not yet" outputs, air cut it first (on a laser, use Dry run) and please tell us how it went at
[support@camshape.app](mailto:support@camshape.app). It's the most useful thing an early tester
can do.

Each machine has its own tool library, limits, travel and units, under **Setup → Machines…**.
You can add your own lines to the start and end of the G-code and at each tool change.

camshape makes G-code files: send them with the program you already use (gSender, UGS,
ioSender, CNCjs…). **Save & open in sender** saves the file and opens it in your sender.

---

## Importing from Onshape

Click **From Onshape…** and paste a link to a Part Studio.

camshape uses an Onshape **API key**, which stays on your computer. To make one: in Onshape, click
your name → **My account** → **Developer** → **Create new API key**, with read permission.
(Personal accounts can have two keys.)

Onshape limits how many API calls each account makes per year (for example 2,500 on the Standard
plan). Importing a part uses 2 calls and refreshing it uses 1; the Onshape dialog shows how many
camshape has used. **Refresh from Onshape** brings in your latest changes, tells you what
changed, and keeps your operations on the same outlines.

---

## Safety

CNC machines can hurt you and break themselves. camshape checks a lot, but it can't see your
machine.

- **Air cut every new job first:** set Z zero well above the stock (or run the air-cut export)
  and watch the whole program run before cutting material.
- Measure your stock with calipers and enter the real thickness.
- Check every operation camshape suggests. **✨ Shape it** is a starting point, not a guarantee.
- Keep a hand near the stop button.

---

## Feedback and known limits

Click **Report a problem** (the speech bubble at the top of camshape), say what happened, and
save the file. Email it to [support@camshape.app](mailto:support@camshape.app). camshape never
sends anything by itself.

The file holds the app's version, the kind of computer, the last few errors (which can name a file,
part or tool) and a short summary of your job, such as its operation types and kind of machine. The
job itself goes in only if you tick the box. Your Onshape keys and links never do.

Known limits in 0.4.5 (the full list, with workarounds, is on the
[known issues](https://camshape.app/known-issues/) page):

- The other router controllers, CO2 and fiber lasers, and lasers on grbl 1.1 haven't run on a real
  machine yet (see [Supported machines](#supported-machines)).
- A 3D finish with no roughing before it cuts the whole depth in one go. Add a 3D rough first.
- The installers aren't code-signed yet, so Windows and macOS warn you the first time.
- camshape makes G-code files; it doesn't stream them to the machine. Use your usual sender.

---

## License

camshape is free during early access. © 2026 CAMSHAPE LLC. All rights reserved.

Using camshape means you agree to its [license agreement](EULA.md), which includes important
safety terms. camshape is built with open-source software, listed with its licenses in the
[third-party notices](THIRD-PARTY-NOTICES.md). You can read both in the app under
**Settings → About**.

This repository holds only the installers and update files. camshape's source code is not here.

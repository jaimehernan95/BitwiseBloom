# Bitwise Bloom

Bitwise Bloom is a dependency-free garden for exploring binary values. Look through a crisp, locally drawn SVG garden window, flip eight bit dials, and watch the flowers respond.

## Explore the garden

- Each dial represents one bit, from **BIT 7** (128) through **BIT 0** (1). A `1` opens its flower; a `0` keeps it a closed bud.
- The live binary pattern and decimal value update together. A fresh, unsigned visit starts at `10010011` (147); **Reset garden** restores `01101011` (107).
- Use the climate dial to switch between clear day, overcast, light rain, rain, fog, night, night rain, and snow.
- **Sound** starts off. Turn it on for quiet, locally generated ambience that changes with the climate; switching it off stops and releases the browser audio context. No sound plays before the keeper turns it on.

## Check the practice bed

BED-1 compares the live pattern with two written references: seed packet `01101011` and garden card `01100011`. Those references differ at BIT 3, so the bed stays **HELD** until both references agree and the live pattern matches them.

Signing saves the bed record, signed time, and the stamp “Practice bed. This does not authorize watering.” in this browser's `localStorage`. The signed bed reopens read-only; **Reset garden** removes the saved record and starts a new check. Nothing is sent to a server, and the signature is not authorization to water.

## Preview locally

From the repository root, start Python's built-in web server:

```sh
python3 -m http.server 8000 --directory public
```

Open <http://localhost:8000>. No package installation or build step is required.

## Deploy on Render

Create a **Static Site** connected to this repository with:

- **Build command:** leave blank
- **Publish directory:** `public`

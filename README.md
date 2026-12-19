# BitwiseBloom

A dependency-free static website.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000 --directory public
```

Then open <http://localhost:8000>.

## Deploy on Render

Create a **Static Site** connected to this repository and use:

- **Build command:** leave blank
- **Publish directory:** `public`

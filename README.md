# Cosmic Scale & Universe Explorer

An interactive, single-file web application that lets you zoom smoothly from human scale all the way out to the edge of the Observable Universe.

I built this because numbers like "93 billion light-years" or "2,150 solar radii" are hard to picture on paper. Being able to scroll seamlessly from a person standing next to a blue whale, past planets and hypergiant stars, and out into galaxy superclusters makes those jumps in scale click a lot faster.

## What's Inside

- **Logarithmic Scale Slider & Wheel Zoom:** Scrub smoothly across 27 orders of magnitude using the slider, mouse wheel, or touch gestures without losing precision at smaller scales.
- **Auto-Zoom Tour:** Hit play to sit back and watch a continuous guided zoom from Earth all the way out to cosmic filaments.
- **23 Record Holders:** Covers the largest known objects across biology, architecture, planets, stars, black holes, galaxies, and large-scale structures—including *Armillaria ostoyae*, Olympus Mons, Stephenson 2-18, TON 618, IC 1101, and the Hercules–Corona Borealis Great Wall.
- **Side-by-Side Comparator:** Pick any two objects in the catalog to see their exact size ratio (for example, how many Earths fit across Stephenson 2-18).
- **Filterable Catalog:** Browse by category or click any card to jump straight to that object's scale in the main viewport.

## Running It Locally

There are no build steps, bundlers, or external dependencies to install.

1. Download or clone `index.html`.
2. Open the file directly in any modern browser (Chrome, Firefox, Safari, or Edge).

## How the Scaling Works

Because linear scaling would make everything smaller than a galaxy invisible at cosmic distances, the viewport maps camera distance on a base-10 logarithmic curve ($10^0$ to $10^{26.94}$ meters). As you zoom out, objects smoothly fade in when they enter a readable screen-size threshold and fade out once they shrink below a few pixels, keeping the canvas uncluttered at every zoom level.

## Data Notes

Measurements for terrestrial structures, planets, and well-studied stars follow standard astronomical and scientific consensus values. For extreme deep-space structures (like TON 618's event horizon or the Hercules–Corona Borealis Great Wall), figures represent current peer-reviewed observational estimates.

## License

Feel free to use, modify, or share this project for learning, teaching, or personal experiments.

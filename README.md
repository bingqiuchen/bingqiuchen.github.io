# 3D Dust Density in the Milky Way

[Explore the interactive map](https://bingqiuchen.github.io/GDR4_XP3D/) · [Home](https://bingqiuchen.github.io/)

The map shows dust within 5 kpc of the Sun. It traces dust density with differential reddening inferred from Gaia DR4 parallaxes and XP reddenings calibrated against LAMOST star-pair measurements.

Select a radius of 1, 2, or 5 kpc. Drag to rotate, scroll to zoom, and hover over a point to inspect its coordinates, density, and conditional uncertainty. Use the distance and height controls to isolate a region. Enable **Cloud names** in any view to see familiar names for 48 molecular clouds and associated star-forming regions. Choose a name from the alphabetical list to highlight it. The viewer expands the radius when necessary. Zoom or rotate to reveal labels hidden by crowding.

## Cloud positions

These labels mark approximate locations. Different parts of an extended cloud can lie at different distances. Label placement follows the distance and height controls. The density threshold and quality filters apply to the dust samples.

The positions combine three representative sightlines from the map (Taurus, Ophiuchus, and Orion A), 42 cloud and star-forming region positions from [Zucker et al. (2020), Table A.1](https://doi.org/10.26093/cds/vizier.36330051), and three maser positions from [Reid et al. (2019), Table 1](https://vizier.cds.unistra.fr/viz-bin/VizieR?-source=J/ApJ/885/131) for Cat’s Paw, Monkey Head, and Pacman. For regions with multiple Zucker sightlines, we generally use the published sightline with the smallest sum of three-dimensional distances to the others. Orion B uses the sightline at Galactic longitude 206.4° and latitude −15.4°.

## Files

- `GDR4_XP3D/index.html` contains the complete viewer, including the data, styles, and JavaScript. Download the file and open it in a browser to use the map offline.
- `index.html` links to the viewer.
- `HR7_3D/index.html` redirects visitors from the previous address.
- `.nojekyll` lets GitHub Pages serve the static files directly.

## Data

The interactive map uses a subsample for visualization. The full density and cumulative reddening tables are intended for release through the [National Astronomical Data Center](https://nadc.china-vo.org/res/r101967/).

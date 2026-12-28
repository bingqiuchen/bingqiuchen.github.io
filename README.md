# 3D Dust Density in the Milky Way

[Explore the interactive map](https://bingqiuchen.github.io/GDR4_XP3D/) · [Home](https://bingqiuchen.github.io/)

The map shows dust within 5 kpc of the Sun. It traces dust density with differential reddening inferred from Gaia DR4 parallaxes and XP reddenings calibrated against LAMOST star-pair measurements.

Select a radius of 1, 2, or 5 kpc. Drag to rotate, scroll to zoom, and hover over a point to inspect its coordinates, density, and conditional uncertainty. Use the distance and height controls to isolate a region. Enable **Cloud names** in any view to see familiar names for 43 molecular clouds and associated star-forming regions. Choose a name from the alphabetical list to highlight it. The viewer switches to a radius with a suitable sample when necessary. Zoom or rotate to reveal labels hidden by crowding.

## Cloud positions

Cloud names mark approximate locations for visual orientation. They are not new cloud distance measurements. A cloud can extend over a range of distances or contain multiple layers.

We used the original Taurus, Ophiuchus and Orion A sightlines, cloud directions and distances from [Zucker et al. (2020), Table A.1](https://doi.org/10.26093/cds/vizier.36330051), and maser positions from [Reid et al. (2019), Table 1](https://vizier.cds.unistra.fr/viz-bin/VizieR?-source=J/ApJ/885/131). Where several sightlines sample the same region, we checked alternative sightlines for that region. We looked for a peak in the native differential reddening averaged within 0.5° of a reference direction, within 15% of its reference distance. We required a connected group of neighboring pixels with consistent peak distances and chose a representative peak with background-star support. Five candidates with uncertain associations were omitted.

Each radius samples the map on a different grid. The marker sits on an actual displayed sample within one grid spacing of the representative peak, within 6° on the sky and 10% in heliocentric distance. Marker positions can therefore shift slightly between views. The distance shown with a name refers to the representative peak. The viewer omits markers without a suitable sample at the current radius and hides markers excluded by the filters.

## Files

- `GDR4_XP3D/index.html` contains the complete viewer, including the data, styles, and JavaScript. Download the file and open it in a browser to use the map offline.
- `index.html` links to the viewer.
- `HR7_3D/index.html` redirects visitors from the previous address.
- `.nojekyll` lets GitHub Pages serve the static files directly.

## Data

The interactive map uses a subsample for visualization. The full density and cumulative reddening tables are intended for release through the [National Astronomical Data Center](https://nadc.china-vo.org/res/r101967/).

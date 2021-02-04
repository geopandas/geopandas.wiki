# GeoPandas Introduction

GeoPandas is an open-source project to make working with geospatial data in Python easier. GeoPandas combines the capabilities of pandas and shapely (python interface to the GEOS library), providing geospatial operations in pandas and a high-level and performant interface to multiple geometries to shapely. It combines the power of the whole ecosystem of geo tools by building upon the capabilities of many other libraries including pygeos (vectorized GEOS API), fiona (reading/writing data with GDAL), pyproj (projections), rtree (spatial index), ... GeoPandas enables you to easily do operations in python that would otherwise require desktop applications like ArcGIS or QGIS or a spatial database such as PostGIS.

# Project ideas

We have two projects for GSoC 2021: _**Pure Python GeoPackage IO**_ and _**Beautiful maps made simple: a static plotting project**_

_Note: This list is still work in progress._

## Pure Python GeoPackage IO

GeoPandas currently depends on fiona to read and write most of the file formats. fiona, in turn, depends on GDAL, a mighty C library which allows reading almost any GIS file. However, installing fiona and GDAL can be cumbersome due to various dependency conflicts, which are not always easy to resolve. 

GeoPandas would like to keep fiona around, but make it optional. However, to keep reading and writing the most common GIS files even without fiona installed, it needs to replace it. The new implementation should not depend on GDAL or any other C library but should ideally use pure Python to avoid similar issues we have now. 

We do not want to replace the full capability of fiona. Still, we would like to provide a basic functionality most users need, knowing that there's always the possibility of installing and using fiona if required. We aim to have native ability to read and write three most widely used geospatial file formats - ESRI Shapefile, GeoPackage and GeoJSON. Two of those, ESRI Shapefile and GeoJSON are almost ready thanks to existing JSON functionality in GeoPandas and the open source ecosystem (pyshp). GeoPandas can already generate GeoJSON-like output and create GeoDataFrames from JSON, and the methods need only minor amendments. Support of ESRI Shapefile is in the proof-of-a-concept stage (see PR [#1580](https://github.com/geopandas/geopandas/pull/1580)) in a relatively light-weight implementation thanks to pyshp, which deals with the file format itself. 

However, such a stable possibility as we have with ESRI Shapefile does not seem to exist for GeoPackage yet. We have started exploring the options in a package called `pgpkg` and we believe that it is the right way forward. The GSoC project should take the proof-of-a-concept from `pgpkg` and turn it into a production-ready library linked directly to GeoPandas to deliver pure Python interface to GeoPackage, limited to the reading and writing of vector data. Once finished, GeoPandas should quickly read and write vector files with the full support of layers without fiona or GDAL. 

### Skills

- Experience with GIS file formats
- Familiarity with GeoPandas data structures (GeoSeries, GeoDataFrame)

### Difficulty level

- intermediate

### Mentors

- [Martin Fleischmann](https://github.com/martinfleis)
- Joris van den Bossche??
- [Brendan Ward](https://github.com/brendan-ward)
- ??

### Resources

Official GeoPackage Standard Specification

- [http://www.geopackage.org](http://www.geopackage.org/)

Starting point:
- [pgpkg](https://github.com/brendan-ward/pgpkg) (already vectorized and uses `pygeos`; needs update and validation against the spec)

Relevant Python projects

- [https://github.com/achapkowski/pygeopackage](https://github.com/achapkowski/pygeopackage)
- [https://gitlab.com/GitLabRGI/erdc/geopackage-python](https://gitlab.com/GitLabRGI/erdc/geopackage-python)
- [https://github.com/brendan-ward/pyogrio](https://github.com/brendan-ward/pyogrio)
- [https://github.com/Toblerity/Fiona](https://github.com/Toblerity/Fiona)

ESRI Shapefile implementation
- [POC: pyshp IO for Shapefile #1580](https://github.com/geopandas/geopandas/pull/1580)
- [https://github.com/GeospatialPython/pyshp](https://github.com/GeospatialPython/pyshp)


***


## Beautiful maps made simple: a static plotting project

GeoPandas currently covers a broad range of geospatial tasks, from data exploration to advanced analysis. However, one moment may tempt the user to use different software - plotting. GeoPandas can create static maps based on matplotlib, but they are a bit basic at the moment. It isn't straightforward to generate a complex map in a production-quality which can go straight to an academic journal or an infographic. We want to change this and remove barriers which we currently have and make it simple to create beautiful maps.

The project is composed of multiple tasks. We need to link matplotlib functionality better, to remove existing limitations of plot customisation. We should rework how the legend works and allow its easy adaptation to users' needs. Adding scale bar, north arrow, and other cartographic features (e.g. graticules) should be straightforward. And more.

GeoPandas can already do many advanced styling; it is just not entirely (or at all) documented. That should change - the project should produce a series of examples showcasing both existing capabilities and those added during the summer.

We need to diagnose what is required, fix bugs we are aware of and bring new features closely linked to the existing plotting ecosystem built around matplotlib and GeoPandas.

The project is a cooperation with matplotlib team.

### Skills

- Experience with plotting
- Familiarity with GeoPandas and matplotlib

### Difficulty level

- intermediate

### Mentors

- [Martin Fleischmann](https://github.com/martinfleis)
- Joris van den Bossche??
- [Elliott Sales de Andrade](https://github.com/qulogic) (matplotlib)

### Resources

GeoPandas plotting issues

- [https://github.com/geopandas/geopandas/issues?q=is%3Aopen+is%3Aissue+label%3Aplotting](https://github.com/geopandas/geopandas/issues?q=is%3Aopen+is%3Aissue+label%3Aplotting)

Relevant Python packages

- [https://matplotlib.org/](https://matplotlib.org/)
- [https://splot.readthedocs.io](https://splot.readthedocs.io/)
- [https://residentmario.github.io/geoplot/index.html](https://residentmario.github.io/geoplot/index.html)
- [https://github.com/pysal/legendgram](https://github.com/pysal/legendgram)
- [https://github.com/ppinard/matplotlib-scalebar](https://github.com/ppinard/matplotlib-scalebar)
- [https://scitools.org.uk/cartopy/docs/latest/index.html](https://scitools.org.uk/cartopy/docs/latest/index.html)
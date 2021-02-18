# GeoPandas Introduction

GeoPandas is an open-source project that makes it easier to work with geospatial data in Python. GeoPandas combines the capabilities of pandas and shapely (python interface to the GEOS library), providing geospatial operations in pandas and a high-level and performant interface to multiple geometries to shapely. It combines the power of the whole ecosystem of geo tools by building upon the capabilities of many other libraries including pygeos (vectorized GEOS API), fiona (reading/writing vector data with GDAL), pyproj (projections), rtree (spatial index), and others. GeoPandas enables you to easily do operations in Python that would otherwise require desktop applications like ArcGIS or QGIS or a spatial database such as PostGIS.

# Project ideas

We have two projects for GSoC 2021: _**Pure Python GeoPackage IO**_ and _**Beautiful maps made simple: a static plotting project**_

## Pure Python GeoPackage IO

GeoPandas currently depends on fiona to read and write geospatial file formats. fiona, in turn, depends on GDAL, a mighty C library which allows reading almost any GIS file. However, installing fiona and GDAL can be cumbersome due to various dependency conflicts, which are not always easy to resolve. 

To make it easier to get started with GeoPandas, we would like to make fiona an optional dependency.  In order to do so, GeoPandas needs to support alternative file I/O that does not depend on GDAL or any additional C library; it should support this functionality purely in Python.  We do not want to replace the full capability of fiona; fiona can still be optionally installed by those that need the full suite of capabilities. 

We would like to enable native Python support for reading and writing the three most widely used geospatial file formats: 

* GeoJSON: nearly complete
* ESRI Shapefile: proof of concept
* GeoPackage: this project

GeoPandas can already generate GeoJSON-like output and create GeoDataFrames from JSON, and the methods need only minor amendments to fully support GeoJSON I/O. 

Preliminary support for ESRI Shapefiles has been developed (see PR [#1580](https://github.com/geopandas/geopandas/pull/1580)) using a relatively light-weight implementation based on pyshp, which deals with the file format itself. 

We have started prototyping GeoPackage support in a package called `pgpkg` and we believe this could become the basis for support within GeoPandas.

The GSoC project should expand and refine `pgpkg` and turn it into a production-ready library linked directly to GeoPandas to deliver pure Python interface to GeoPackage, limited to the reading and writing of vector data. Major tasks include updating the code to correctly support the GeoPackage specification, adding tests, and integrating within GeoPandas.

This project will contribute toward enabling GeoPandas to natively read and write vector files without fiona or GDAL. 

### Skills

- Experience with vector GIS file formats
- Familiarity with GeoPandas data structures (GeoSeries, GeoDataFrame)

### Difficulty level

- intermediate

### Mentors

- [Joris Van den Bossche](https://github.com/jorisvandenbossche)
- [Martin Fleischmann](https://github.com/martinfleis)
- [Brendan Ward](https://github.com/brendan-ward)

### Resources

GeoPackage implementation

- [Official GeoPackage Standard Specification](http://www.geopackage.org/)
- Prototype: [pgpkg](https://github.com/brendan-ward/pgpkg) (already vectorized and uses `pygeos`; needs update and validation against the spec)

Relevant Python projects

- [https://github.com/achapkowski/pygeopackage](https://github.com/achapkowski/pygeopackage)
- [https://gitlab.com/GitLabRGI/erdc/geopackage-python](https://gitlab.com/GitLabRGI/erdc/geopackage-python)
- [https://github.com/brendan-ward/pyogrio](https://github.com/brendan-ward/pyogrio)
- [https://github.com/Toblerity/Fiona](https://github.com/Toblerity/Fiona)

ESRI Shapefile implementation
- Proof of Concept: [pyshp IO for Shapefile #1580](https://github.com/geopandas/geopandas/pull/1580)
- [https://github.com/GeospatialPython/pyshp](https://github.com/GeospatialPython/pyshp)


***


## Beautiful maps made simple: a static plotting project

GeoPandas currently covers a broad range of geospatial tasks, from data exploration to advanced analysis. However, one moment may tempt the user to use different software - plotting. GeoPandas can create static maps based on matplotlib, but they are a bit basic at the moment. It isn't straightforward to generate a complex map in a production-quality which can go straight to an academic journal or an infographic. We want to change this and remove barriers which we currently have and make it simple to create beautiful maps.

The project is composed of multiple tasks. We need to link matplotlib functionality better, to remove existing limitations of plot customisation. We should rework how the legend works and allow its easy adaptation to users' needs. Adding scale bar, north arrow, and other cartographic features (e.g. graticules) should be straightforward. And more, depending on the student's analysis.

We need to diagnose what is required, fix bugs we are aware of and bring new features closely linked to the existing plotting ecosystem built around matplotlib and GeoPandas.

The project is a cooperation with matplotlib team.

### Skills

- Experience with plotting
- Familiarity with GeoPandas and matplotlib

### Difficulty level

- intermediate

### Mentors

- [Joris Van den Bossche](https://github.com/jorisvandenbossche)
- [Martin Fleischmann](https://github.com/martinfleis)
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
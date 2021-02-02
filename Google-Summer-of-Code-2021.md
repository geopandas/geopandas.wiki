# GeoPandas Introduction

GeoPandas is an open-source project to make working with geospatial data in Python easier. GeoPandas combines the capabilities of pandas and shapely (python interface to the GEOS library), providing geospatial operations in pandas and a high-level and performant interface to multiple geometries to shapely. It combines the power of the whole ecosystem of geo tools by building upon the capabilities of many other libraries including pygeos (vectorized GEOS API), fiona (reading/writing data with GDAL), pyproj (projections), rtree (spatial index), ... GeoPandas enables you to easily do operations in python that would otherwise require desktop applications like ArcGIS or QGIS or a spatial database such as PostGIS.

# Project ideas

_Note: This list is still work in progress._

## Pure Python GeoPackage IO

GeoPandas currently depends on fiona to read and write most of the file formats. fiona, in turn, depends on GDAL, a mighty C library which allows reading almost any GIS file. However, installing fiona and GDAL can be cumbersome due to various dependency conflicts, which are not always easy to resolve. 

GeoPandas would like to keep fiona around, but make it optional. However, to keep reading and writing the most common GIS files even without fiona installed, it needs to replace it. The new implementation should not depend on GDAL or any other C library but should ideally use pure Python to avoid similar issues we have now. 

We do not want to replace the full capability of fiona. Still, we would like to provide a basic functionality most users need, knowing that there's always the possibility of installing and using fiona if required. We aim to have native ability to read and write three most widely used geospatial file formats - ESRI Shapefile, GeoPackage and GeoJSON. Two of those, ESRI Shapefile and GeoJSON are almost ready thanks to existing JSON functionality in GeoPandas and the open source ecosystem (pyshp). GeoPandas can already generate GeoJSON-like output and create GeoDataFrames from JSON, and the methods need only minor amendments. Support of ESRI Shapefile is in the proof-of-a-concept stage (see PR [#1580](https://github.com/geopandas/geopandas/pull/1580)) in a relatively light-weight implementation thanks to pyshp, which deals with the file format itself. 

However, such a stable possibility as we have with ESRI Shapefile does not seem to exist for GeoPackage. While there are some (maybe partial) Python interfaces (see Resources), it needs to be explored if we can rely on them or if we have to write our tooling. 

The GSoC project's goal is to deliver pure Python interface to GeoPackage, limited to the reading and writing of vector data. Once finished, GeoPandas should quickly read and write vector files with the full support of layers without fiona or GDAL. The result can entirely depend on existing tooling, if we consider it stable enough (as pyshp) or create new bespoke tooling.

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

Possible starting point:
- [pgpkg](https://github.com/brendan-ward/pgpkg) (already vectorized and uses `pygeos`; needs update and validation against the spec)

Relevant Python projects

- [https://github.com/achapkowski/pygeopackage](https://github.com/achapkowski/pygeopackage)
- [https://gitlab.com/GitLabRGI/erdc/geopackage-python](https://gitlab.com/GitLabRGI/erdc/geopackage-python)
- [https://github.com/brendan-ward/pyogrio](https://github.com/brendan-ward/pyogrio)
- [https://github.com/Toblerity/Fiona](https://github.com/Toblerity/Fiona)

ESRI Shapefile implementation
- [POC: pyshp IO for Shapefile #1580](https://github.com/geopandas/geopandas/pull/1580)
- [https://github.com/GeospatialPython/pyshp](https://github.com/GeospatialPython/pyshp)
# GeoPandas Introduction

GeoPandas is an open-source project that makes it easier to work with geospatial data in Python. GeoPandas combines the capabilities of pandas and shapely (python interface to the GEOS library), providing geospatial operations in pandas and a high-level and performant interface to multiple geometries to shapely. It combines the power of the whole ecosystem of geo tools by building upon the capabilities of many other libraries including pygeos (vectorized GEOS API), fiona (reading/writing vector data with GDAL), pyproj (projections), rtree (spatial index), and others. GeoPandas enables you to easily do operations in Python that would otherwise require desktop applications like ArcGIS or QGIS or a spatial database such as PostGIS.

## Contributing Guide for Students

Please see the [NumFOCUS Contributing Guide for Students](https://github.com/numfocus/gsoc/blob/master/CONTRIBUTING-students.md) for helpful suggestions on putting together your project ideas and preparing your proposal.

## Proposal template

Ideally, you should use [the template](https://docs.google.com/document/d/18Z26rpfrUfORR9J8ZsoAJGjArysG0zjj3Drq1ehr2Y4/edit?usp=sharing) to write your proposal.

# Project ideas

We have four project ideas for GSoC 2022: 
- [Pure Python GeoPackage IO](https://github.com/geopandas/geopandas/wiki/Google-Summer-of-Code-2022#pure-python-geopackage-io), 
- [S2 - bringing spherical geometry to Python](https://github.com/geopandas/geopandas/wiki/Google-Summer-of-Code-2022#s2---bringing-spherical-geometry-to-python), 
- [GeoPandas - Dask bridge to scale geospatial analysis](https://github.com/geopandas/geopandas/wiki/Google-Summer-of-Code-2022#geopandas---dask-bridge-to-scale-geospatial-analysis)
- [Beautiful maps made simple: a static plotting project](https://github.com/geopandas/geopandas/wiki/Google-Summer-of-Code-2022#beautiful-maps-made-simple-a-static-plotting-project).

## Pure Python GeoPackage IO

GeoPandas currently depends on Fiona or Pyogrio to read and write geospatial file formats. Those, in turn, depends on GDAL, a mighty C library which allows reading almost any GIS file. However, installing fiona and GDAL can be cumbersome due to various dependency conflicts, which are not always easy to resolve. 

To make it easier to get started with GeoPandas, we would like to make GDAL an optional dependency.  In order to do so, GeoPandas needs to support alternative file I/O that does not depend on GDAL or any additional C library; it should support this functionality purely in Python.  We do not want to replace the full capability of fiona; fiona can still be optionally installed by those that need the full suite of capabilities. 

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

### Project size

~175 hours

### Mentors

- [Joris Van den Bossche](https://github.com/jorisvandenbossche)
- [Martin Fleischmann](https://github.com/martinfleis)
- [Brendan Ward](https://github.com/brendan-ward)

### Resources

GeoPackage implementation

- [Official GeoPackage Standard Specification](http://www.geopackage.org/)
- Prototype: [pgpkg](https://github.com/geopandas/pgpkg) (already vectorized and uses `pygeos`; needs update and validation against the spec)

Relevant Python projects

- [https://github.com/achapkowski/pygeopackage](https://github.com/achapkowski/pygeopackage)
- [https://gitlab.com/GitLabRGI/erdc/geopackage-python](https://gitlab.com/GitLabRGI/erdc/geopackage-python)
- [https://github.com/geopandas/pyogrio](https://github.com/geopandas/pyogrio)
- [https://github.com/Toblerity/Fiona](https://github.com/Toblerity/Fiona)

ESRI Shapefile implementation
- Proof of Concept: [pyshp IO for Shapefile #1580](https://github.com/geopandas/geopandas/pull/1580)
- [https://github.com/GeospatialPython/pyshp](https://github.com/GeospatialPython/pyshp)


***

## S2 - bringing spherical geometry to Python

GeoPandas currently assumes that all geometries it operates on are planar and uses the GEOS C library to manage them. Unfortunately, that means that any point on earth needs to be represented in a projected coordinate system (in meters, feet and alike) to work correctly. While that is a standard approach in GIS, it may be suboptimal for some applications. Another option is to replace GEOS with S2, a geometry engine representing data on a three-dimensional sphere, similarly to the implementation in the sf package in R. However, the interface between S2, written in C++, and Python does not currently exist (at least in a reliable form). 

The GSoC project should explore potential development paths and result in a functional prototype of S2 Python bindings that could be exposed to a user similarly to how PyGEOS exposes GEOS capabilities and eventually embedded in GeoPandas as a second geometry engine.  

### Skills

- Experience with Python and C/C++
- Experience in wrapping C++ libraries in Python is welcome

### Difficulty level

- advanced

### Project size

~350 hours

### Mentors

- [Benoît Bovy](https://github.com/benbovy)
- [Joris Van den Bossche](https://github.com/jorisvandenbossche)
- [Brendan Ward](https://github.com/brendan-ward)


### Resources

- Ongoing discussion: https://github.com/geopandas/community/issues/10
- The S2 library from google: https://s2geometry.io/
- R bindings for this: https://r-spatial.github.io/s2/
- Announcement from R's `sf` that they will use S2 by default: https://r-spatial.org/r/2020/06/17/s2.html#sf-10-goodbye-flat-earth-welcome-s2-spherical-geometry
- A geopandas issue about this: https://github.com/geopandas/geopandas/issues/2098
- Python/NumPy compatible geographical index based on s2geometry: https://github.com/benbovy/pys2index


***


## GeoPandas - Dask bridge to scale geospatial analysis

Dask ([https://dask.org/](https://dask.org/)) is a library that brings parallel and distributed computing to the PyData ecosystem. For example, it provides a Dask DataFrame that consists of partitioned pandas DataFrames. Each partition can be processed by a different process enabling the computation to be done in parallel or even out-of-core.

GeoPandas operations relying on GEOS are currently all single-threaded, which severely limits the scalability of its usage and leaves most of the CPU cores just laying around, doing nothing.

However, Dask could provide ways to scale geospatial operations in GeoPandas in a similar way it does it with pandas. There has been some effort to build a bridge between Dask and GeoPandas, currently taking the shape of the [dask-geopandas library](https://github.com/geopandas/dask-geopandas). While that already supports basic parallelisation, some of the advanced components are not ready yet.

This project should further extend the package enabling distributed spatial indexing, overlapping computation, and a range of other methods (e.g. `overlay`, `plot`), aiming to get closer to a production-ready stage. The project may involve contributions to Dask directly to add potential required support in the upstream library.
 
### Skills

- Experience with Dask
- Familiarity with GeoPandas

### Difficulty level

- advanced

### Project size

~175/350 hours (flexible, depending on the specification of the project proposal)

### Mentors

- [Joris Van den Bossche](https://github.com/jorisvandenbossche)
- [Martin Fleischmann](https://github.com/martinfleis)

### Resources

Current development

- https://github.com/geopandas/dask-geopandas

Initial efforts and proof of a concept

- https://github.com/mrocklin/dask-geopandas

Dask documentation

- https://dask.org/

***

## Beautiful maps made simple: a static plotting project

GeoPandas currently covers a broad range of geospatial tasks, from data exploration to advanced analysis. However, one moment may tempt the user to use different software - plotting. GeoPandas can create static maps based on matplotlib, but they are a bit basic at the moment. It isn't straightforward to generate a complex map in a production-quality which can go straight to an academic journal or an infographic. We want to change this and remove barriers which we currently have and make it simple to create beautiful maps.

The project is composed of multiple tasks. We need to link matplotlib functionality better, to remove existing limitations of plot customisation. We should rework how the legend works and allow its easy adaptation to users' needs. Adding scale bar, north arrow, and other cartographic features (e.g. graticules) should be straightforward. And more, depending on the student's analysis.

We need to diagnose what is required, fix bugs we are aware of and bring new features closely linked to the existing plotting ecosystem built around matplotlib and GeoPandas.

### Skills

- Experience with plotting
- Familiarity with GeoPandas and matplotlib

### Difficulty level

- intermediate

### Project size

~175 hours

### Mentors

- [Joris Van den Bossche](https://github.com/jorisvandenbossche)
- [Martin Fleischmann](https://github.com/martinfleis)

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


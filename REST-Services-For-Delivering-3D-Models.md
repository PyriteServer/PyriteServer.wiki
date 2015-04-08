# Recap

The Pyrite project demonstrates an end-to-end pipeline for building very large 3D models then delivering them to rich 3D clients such as Unity using cloud services.  The project is divided into:
- *processing pipeline* - reworks models and textures delivers them into cloud storage.
- *services* - reads metadata and models, provides efficient spatial indexes and query tools
- *clients* - uses services to renderer models into world coordinate space.

This document focuses on the services portion of the pipeline.

# Overview
Pyrite Server fits between data and client to manage discovery and data access.  Discovery services enable clients to enumerate available [[Sets]], and information required by clients to render those sets.  Model services that provide secureable query and download stored model and texture information.

### Discovery Services
Discovery provides RESTful exploration of the Set/Version/Detail Level metadata (see [[Data Model]] for more details)

```
/sets
/sets/{setName}
/sets/{setName}/{version}
```

### Model Services
Model services provide two different modes of access to the stored 3D data.  Query 
```
/sets/{setName}/{version}/models/{lod}/query/{xmin},{ymin},{zmin},{xmax},{ymax},{zmax}
/sets/{setName}/{version}/models/{lod}/{x},{y},{z}
/sets/{setName}/{version}/textures/{lod}/{x},{y},{z}
```
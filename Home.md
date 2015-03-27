#About#
DX Cube Server is an experimental project that manages and delivers sets of 3D models from cloud storage service such as Azure Blob Store.  The models are carved into uniformly sized cubes in storage hence the name.

##Digest##
The project is a RESTful IIS/ASP.NET Web API that sits on-top of a pluggable storage provider with access to data and metadata for 3D models.  It is roughly divided into two suites of services:  

- Metadata discovery - enables clients to discover the 3D object sets in storage.
- Asset streaming - delivery of the cube metadata, models, and textures.

##Contributing Guide##
Seen something that you'd like to fix?  Or interested in contributing to this project?  Read the [[Contributor Guide]] first.

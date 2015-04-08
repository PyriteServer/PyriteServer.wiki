The Pyrite system data model is composed as follows:

- [[Set Index]]
  - [[Set Version Metadata]]
    - [[Detail Level Metadata]]
      - [[Model Metadata]]
      - [[Model]]
      - [[Textures]]

The model is persisted as a series JSON metadata and 3D asset documents linked by partial or fully qualified URLs from Set Index downwards.  For our first round of prototypes we enabled data to be file, clear HTTP, and Azure Blob/SAS references.

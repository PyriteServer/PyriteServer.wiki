#EBO Specification#

##Overview##
The EBO file format is a simple mesh format optimized for streaming mesh data.  The format is used in Pyrite3D to reduce file size and client resource requirements for loading and parsing mesh data at run-time.  The EBO acronym stands for _exploded binary obj_ because the traditional WaveFront OBJ format is first cross-joined (exploded) before being written in a compact binary format with back-references for compression.  This permits using vertex data asynchronously before the entire mesh is downloaded.

##Format##

The file begins with a header:
```
uint16 - Total face count

```

Then contains entries of any of the following three types representing a vertex/UV pair:

New vertex and UV
```
uint8 - 0xFF
float32 - vertex X component
float32 - vertex Y component
float32 - vertex Z component
float32 - UV X component
float32 - UV Y component
```

Reference previous vertex only, with new UV
```
uint8 - 0x40
uint32 - The zero based index of a vertex that was previously written into the file
float32 - UV X component
float32 - UV Y component
```

Reference previous vertex and UV
```
uint8 - 0x0
uint32 - The zero based index of a vertex that was previously written into the file
```

The file is then completed with a single byte
```
uint8 - 0x80
```

##Example Parser##
```csharp
		int vertexCount;
		Vector3[] tvertices;
		Vector2[] tuvs;

		using (var s = new MemoryStream(eboBuffer))
		using (var br = new BinaryReader(s))
		{
			// File is prefixed with face count, times 3 for vertices
			vertexCount = br.ReadUInt16() * 3;

			tvertices = new Vector3[vertexCount];
			tuvs = new Vector2[vertexCount];

			for(int i = 0; i < vertexCount; i++)
			{
				switch ((int)br.ReadByte())
				{
				case (0):
					int bufferIndex = (int)br.ReadUInt32();
					tvertices[i] = tvertices[bufferIndex];
					tuvs[i] = tuvs[bufferIndex];
					break;
				case (64):
					bufferIndex = (int)br.ReadUInt32();
					tvertices[i] = tvertices[bufferIndex];
					tuvs[i] = new Vector2(br.ReadSingle(), br.ReadSingle());
					break;
				case (128):
					throw new EndOfStreamException("Unexpectedly hit end of EBO stream");
				case (255):
					tvertices[i] = new Vector3(br.ReadSingle(), br.ReadSingle(), br.ReadSingle());
					tuvs[i] = new Vector2(br.ReadSingle(), br.ReadSingle());
					break;
				}
			}

		}
```

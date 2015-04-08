Riddle me this when is an OctTree not an OctTree - when it's an Octree :)  Octree (short for Octal Tree) is a specialized class of data structure for indexing and storing spatial data such as the cubed models that Pyrite delivers.

I researched many implementations while learning about Octrees. There are many is C/C++, and Java - primarily written with client libraries and most often gaming in mind.  There are many that are close to fitting 80-90% of the problem domain, but invariably fell at one or more show stopping issues these included:

- different/wrong language
- lacked query tools
- incomplete/poorly engineered.
- required Unity/other non-server friendly framework

Much credit to Eric Nevala's [Introduction to OctTrees](http://www.gamedev.net/page/resources/_/technical/game-programming/introduction-to-octrees-r3529) - a great starting point in both understanding and reasonable public domain implementation to seed our development from.

I invested much time in a decent C# Generics implementation untethered from gaming constructors.  Much time was spent in the covariant aspects of the contained types.
## Procedural mesh generation

- [Procedural Modeling](https://www.cs.princeton.edu/courses/archive/spring03/cs426/lectures/16-procedural.pdf)
- Gamasutra: Modelling by numbers
    - [Part One A: The plane](http://gamasutra.com/blogs/JayelindaSuridge/20130903/199457/Modelling_by_numbers_Part_One_A.php)
    - [Part One B: Making planes interesting](http://gamasutra.com/blogs/JayelindaSuridge/20130903/199473/Modelling_by_numbers_Part_One_B.php)
    - [Part Two A: The cylinder](http://gamasutra.com/blogs/JayelindaSuridge/20130905/199626/Modelling_by_numbers_Part_Two_A.php)
    - [Part Two B: Making cylinders interesting](http://gamasutra.com/blogs/JayelindaSuridge/20130905/199627/Modelling_by_numbers_Part_Two_B.php)
- [ProceduralToolkit](https://github.com/Syomus/ProceduralToolkit) by Syomus (See [MeshE.cs](https://github.com/Syomus/ProceduralToolkit/blob/master/MeshE.cs) for implementations of various primitives)

### Signed Distance Fields

- [modeling with distance functions - Inigo Quilez](http://iquilezles.org/www/articles/distfunctions/distfunctions.htm)
### Primitives

- [Creating an icosphere mesh in code](http://blog.andreaskahler.com/2009/06/creating-icosphere-mesh-in-code.html)
- Thinkercad (Autodesk) Platonic Solid Generation [Part 1](https://api.tinkercad.com/libraries/1vxKXGNaLtr/0/docs/topic/Platonic+Solid+Generator+-+Part+1.html), [Part 2](https://api.tinkercad.com/libraries/1vxKXGNaLtr/0/docs/topic/Platonic+Solid+Generator+-+Part+2.html)
- [Creating an Octahedron Sphere in Unity](http://www.binpress.com/tutorial/creating-an-octahedron-sphere/162)
- [Circle (Wikipedia)](http://en.wikipedia.org/wiki/Circle) Useful terminology

### Triangulation

- [Triangulation by Ear Clipping](http://www.geometrictools.com/Documentation/TriangulationByEarClipping.pdf)
- [An algorithm for triangulating multiple 3D polygons](http://www.cs.wustl.edu/~taoju/research/triangulate_final.pdf) - supports triangulation of non-coplanar polygons
- [Delaunay triangulation](http://en.wikipedia.org/wiki/Delaunay_triangulation)

### Boolean Operations

- [Simple and Robust Boolean Operations for Triangulated Surfaces](http://arxiv.org/pdf/1308.4434.pdf)
- [A Fast Triangle-Triangle Intersection Test](http://web.stanford.edu/class/cs277/resources/papers/Moller1997b.pdf)
- [Constructive Solid-Geometry Methods](http://groups.csail.mit.edu/graphics/classes/6.837/F98/talecture/)

### Non-triangular mesh modeling

- [modeling with distance functions](http://iquilezles.org/www/articles/distfunctions/distfunctions.htm)

### Other Operations

- [Clipping a Mesh Against a Plane](http://www.geometrictools.com/Documentation/ClipMesh.pdf)
- [Catmull-Clark subdivision surface](https://en.wikipedia.org/wiki/Catmull%E2%80%93Clark_subdivision_surface)
- [Straight Skeleton](https://en.wikipedia.org/wiki/Straight_skeleton)
- [Creating an Octahedron Sphere in Unity](http://www.binpress.com/tutorial/creating-an-octahedron-sphere/162)

### Scattering and distribution

- [Poisson distribution](http://en.wikipedia.org/wiki/Poisson_distribution)
- [Fast Poisson Disk Sampling in Arbitrary Dimensions](http://www.cs.ubc.ca/~rbridson/docs/bridson-siggraph07-poissondisk.pdf) ([Example Implementation](https://www.jasondavies.com/poisson-disc/))

### Graphs

- [Urquhart graph](http://en.wikipedia.org/wiki/Urquhart_graph)

### Specific constructs

- [Rooms and Mazes: A Procedural Dungeon Generator](http://journal.stuffwithstuff.com/2014/12/21/rooms-and-mazes/)
- [Real-Time Planet Rendering](http://www.mutantstargoat.com/bekos/files/doc/gbekiaris.thesis.msc.pdf)
- [Procedural Generation of 3D Caves for Games on the GPU](http://julian.togelius.com/Mark2015Procedural.pdf)
- [A Survey of Procedural Techniques for City Generation](http://gamesitb.com/SurveyProcedural.pdf)
- [Generation, Rendering and Animation of Polygon Tree Models ](http://www.diva-portal.org/smash/get/diva2:353699/FULLTEXT02.pdf)

### Noise

- [Creating Tileable Noise Maps](http://ronvalstar.nl/creating-tileable-noise-maps/)

## Interop

### File Formats

- [Wavefront .obj file](http://en.wikipedia.org/wiki/Wavefront_.obj_file#Vertex_Normal_Indices_Without_Texture_Coordinate_Indices)
- [COLLADA](http://en.wikipedia.org/wiki/COLLADA)

## Editor UX

- [Curves and Splines](http://catlikecoding.com/unity/tutorials/curves-and-splines/)
- http://www.cs.cmu.edu/~jkh/462_s07/08_curves_splines_part2.pdf
- http://run.usc.edu/cs480-s13/lec08-splines/08-splines.pdf

## UV mapping

### Projection

- [Types of Texture Projection (Softimage)](http://softimage.wiki.softimage.com/xsidocs/tex_basicproc_TypesofTextureProjection.htm)
- [Automatically generating UV coordinates algorithms](http://stackoverflow.com/questions/18578943/automatically-generating-uv-coordinates-algorithms)
- [Cylindrical coordinate system](https://en.wikipedia.org/wiki/Cylindrical_coordinate_system)
- [Spherical coordinate system](https://en.wikipedia.org/wiki/Spherical_coordinate_system)
- [List of common coordinate transformations](https://en.wikipedia.org/wiki/List_of_common_coordinate_transformations)
- [Transformations and Projections](http://paulbourke.net/geometry/transformationprojection/)

### Unfolding

- [Stack Exchange: Given Seams, how do I unfold a mesh](http://gamedev.stackexchange.com/questions/87433/given-seams-how-do-i-unfold-a-mesh)
- [Force-directed graph](http://en.wikipedia.org/wiki/Force-directed_graph_drawing)
  - [Example using D3](http://bl.ocks.org/mbostock/4062045) by mbostock
- [Least Squares Conformal Mapping](http://www.cs.jhu.edu/~misha/Fall09/Levy02.pdf)
- [ABF++: Fast and Robust Angle Based Flattening](https://hal.inria.fr/inria-00105689/document)
- http://www.loria.fr/~petitjea/papers/siggraph02.pdf (not loading)

### Packing

- [Packing Rectangles](http://stackoverflow.com/questions/1213394/algorithm-needed-for-packing-rectangles-in-a-fairly-optimal-way)
- [Texture Packing Algorithm](http://gamedev.stackexchange.com/questions/2829/texture-packing-algorithm)
- [Bottom-Left Bin-Packing Heuristic: An Efficient Implementation](https://www.cs.princeton.edu/~chazelle/pubs/blbinpacking.pdf)

### Tangents

- [Computing Tangent Space Basis Vectors for an Arbitrary Mesh (Lengyel’s Method)](http://www.terathon.com/code/tangent.html)

### Tile Variation

- [Wang Tiles](http://procworld.blogspot.com.br/2013/01/introduction-to-wang-tiles.html)

## Texture baking

- [Curvature map](http://wiki.polycount.com/wiki/Curvature_map)
- Color ID Map
- Normal map for low LoD

## Procedural textures

- [Sobel operator](http://en.wikipedia.org/wiki/Sobel_operator) (edge detection, useful for notmal maps)
- [Intro to Procedural Textures](http://www.upvector.com/?section=Tutorials&subsection=Intro%20to%20Procedural%20Textures)

### Particle-based algorithms

- [Diffusion-limited aggregation](https://www.jasondavies.com/dla/)

## UI

- [A Rasterizing Algorithm for Drawing Curves](http://members.chello.at/~easyfilter/Bresenham.pdf)
- [Unity Editor GUI Primer](http://answers.unity3d.com/questions/360901/editor-timeline-create-his-personnal-gui-timeline-.html#answer-360910)

## Useful algorithms

- [Point in Triangle Test](http://www.blackpawn.com/texts/pointinpoly/)

## General References

- [Geometric Tools Documentation](http://www.geometrictools.com/Documentation/Documentation.html) - multiple relevant articles in PDF format
- [Houdini Surface Operators infografic](https://houdinilearning.wordpress.com/2013/11/29/houdini-sop-tools/)
- [Houdini 14.0 SOP nodes reference](http://www.sidefx.com/docs/houdini14.0/nodes/sop/)

## Marketing

- [The ultimate guide to designing landing pages that convert](https://medium.com/@WebdesignerDepot/the-ultimate-guide-to-designing-landing-pages-that-convert-66c740dbadee)
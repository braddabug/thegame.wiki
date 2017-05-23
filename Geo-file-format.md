Note: This file format may change. It's not final by any means, or even beta, or alpha, or anything.

# Header

First is the header.

* uint32 - Magic number (should be 0x5b198900)
* uint32 - Version
* uint32 - Number of meshes
* uint32 - Number of materials
* uint32 - Number of vertex elements
* uint32 - Vertex stride
* uint32 - Number of vertices
* uint32 - Number of indices
* uint32 - Index element size in bytes
* uint32 - Unused

# Vertex elements

Next is an array of vertex elements. Each vertex element looks like this:

* uint16 - Offset
* uint16 - Format
* uint16 - Usage
* uint8 - Usage index
* uint8 - Input slot

# Materials

Next is an array of materials. Each material looks like this:

* char[260] - Diffuse texture path
* char[260] - Normal texture path
* char[260] - Specular texture path
* float[4] - Diffuse color
* float[4] - Ambient color
* float[4] - Specular color
* float[4] - Emissive color
* float - Power

# Meshes

Next is an array of meshes:

* uint32 - Material index
* uint32 - Number of indices
* uint32 - Number of vertices
* uint32 - First index
* uint32 - First vertex
* uint32 - Unused

# Vertices

Next comes all the vertices. The total length of this is the number of vertices (from the info in the header) multiplied by the vertex stride.

After the vertices there may be some padding to make sure that the total size of the vertex array is a multiple of 8 bytes.

# Indices

Next comes the indices. Just like the vertices, it's a big array. The total size is the number if indices multiplied by the size of each index element.
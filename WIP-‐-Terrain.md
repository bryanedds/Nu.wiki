Terrain is currently in-design. These are developer design artifacts for now.

```F#
// NOTE: doesn't use metalness for now in order to increase number of total materials per terrain.
type TerrainLayer =
    { AlbedoImage : Image Asset
      RoughnessImage : Image Asset
      AmbientOcclusionImage : Image Asset
      NormalImage : Image Asset
      // TODO: figure out the precise relationship between layer scale and tile size
      // TODO: figure out if 'Scale' is the right nomenclature or if it should be 'Repeat' or 'Tile' or some other shit.
      LayerScale : Vector2 }

type SplatMap4 =
    { R : single [][]
      G : single [][]
      B : single [][]
      A : single [][] }

type SplatMap1 =
    { C : single [][] }

type SplatMap =
    | SplatMap4 of ColorMap : Image Asset * SplatMap4 : SplatMap4
    | SplatMap1 of ColorMap : Image Asset * SplatMap1s : SplatMap1 list

type SplatMaterial =
    { SplatMap : SplatMap
      TerrainLayers : TerrainLayer list }

type FlatMaterial =
    { ColorMap : Image Asset
      NormalMap : Image Asset
      RoughnessMap : Image Asset
      MetalnessMap : Image Asset }

type TerrainMaterial =
    | SplatMaterial of SplatMaterial
    | FlatMaterial of FlatMaterial

type BitDepth =
    { BitDepth8
      BitDepth16
      BitDepth32 }

type RawHeightMap =
    { ByteOrder : ByteOrder
      BitDepth : BitDepth
      Resolution : Vector2i
      RawAsset : Raw Asset (* in my clone, I've created a new Raw asset type. *) }

type HeightMap =
    | ImageHeightMap of Image Asset // only supports 8-bit depth on R channel
    | RawHeightMap of RawHeightMap

// NOTE: we're not supporting auto-normalization, so no need to represent normalized min and max heights.
type TerrainDispatcher =
    { Bounds : Box3
      Divisions : int
      HeightMap : HeightMap
      TerrainMaterial : TerrainMaterial }
    member this.Resolution =
        match this.HeightMap with
        | ImageHeightMap image -> Metadata.getTextureSize image
        | RawHeightMap map -> map.Resolution
    member this.QuadSize =
        let resolution = this.Resolution
        v2 this.Bounds.Size.X this.Bounds.Size.Z / v2 (single resolution.X) (single resolution.Y)
```

Generated reference C++ code for loading the height map texture via Assimp if we can confirm that SDL2 isn't able to load 32-bit color channel images -

```C++
#include <assimp/Importer.hpp>
#include <assimp/scene.h>
#include <assimp/postprocess.h>

int main() {
    Assimp::Importer importer;
    const aiScene* scene = importer.ReadFile("HeightMap.png", aiProcessPreset_TargetRealtime_MaxQuality);

    if (scene) {
        // The 'scene' object now contains the loaded texture data.
        // You can access texture information here.

        // For example, you can access the texture width and height:
        unsigned int textureWidth = scene->mTextures[0]->mWidth;
        unsigned int textureHeight = scene->mTextures[0]->mHeight;

        // You can also access texture data directly.
        unsigned char* textureData = scene->mTextures[0]->pcData;

        // Other operations with the texture data...
    } else {
        // Handle the case where loading the texture failed.
    }

    return 0;
}
```
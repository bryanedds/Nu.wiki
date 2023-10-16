Terrain is currently in-design. These are developer design artifacts for now.

```F#
type ByteOrder =
    | LittleEndian
    | BigEndian

type BitDepth =
    | BitDepth8
    | BitDepth16
    | BitDepth32

type RawHeightMap =
    { ByteOrder : ByteOrder
      BitDepth : BitDepth
      Resolution : Vector2i
      RawAsset : Raw AssetTag }

type HeightMap =
    | RawHeightMap of RawHeightMap
    | ImageHeightMap of Image AssetTag // only supports 8-bit depth on R channel

// NOTE: doesn't use metalness for now in order to increase number of total materials per terrain.
type TerrainLayer =
    { AlbedoImage : Image AssetTag
      RoughnessImage : Image AssetTag
      AmbientOcclusionImage : Image AssetTag
      NormalImage : Image AssetTag
      // TODO: figure out the precise relationship between layer scale and tile size
      // TODO: figure out if 'Scale' is the right nomenclature or if it should be 'Repeat' or 'Tile' or something else.
      LayerScale : Vector2 }

type SplatChannel =
    { SplatWeights : single array array }

// NOTE: we'll import RGBA as splat map with 4 channels.
type SplatMap =
    { SplatChannels : SplatChannel array }

type SplatMaterial =
    { AlbedoMap : Image AssetTag
      SplatMap : SplatMap
      TerrainLayers : TerrainLayer array }

type FlatMaterial =
    { AlbedoMap : Image AssetTag
      RoughnessMap : Image AssetTag
      AmbientOcclusionMap : Image AssetTag
      NormalMap : Image AssetTag }

type TerrainMaterial =
    | SplatMaterial of SplatMaterial
    | FlatMaterial of FlatMaterial

// NOTE: we're not supporting auto-normalization, so no need to represent normalized min and max heights.
type TerrainDispatcher =
    { HeightMap : HeightMap
      Divisions : Vector2i
      TerrainBounds : Box3
      TerrainMaterial : TerrainMaterial }
```

WIP branch is here -

https://github.com/bryanedds/Nu/compare/terrain?expand=1
ShaderWriter follows the SPIR-V (and Direct3D) model for images, and provides three image types:
- `sdw::CombinedImage`, declared using `ShaderWriter::declCombinedImg`, is the combination of an `sdw::Sampler` and an `sdw::SampledImage`, and you can sample/fetch directly from it.
- `sdw::Sampler`, declared using `ShaderWriter::declSampler`, represents just a sampler.
- `sdw::SampledImage`, declared using `ShaderWriter::declSampledImg` needs to to be combined with an `sdw::Sampler`, using the `sdw::combine` intrinsic, for you to be able to sample from them.
- `sdw::StorageImage`, declared using `ShaderWriter::declStorageImg`, is a storage image, from which you can load/store and perform atomic operations, when available.

CombinedImage example:
```cpp
auto map = writer.declCombinedImg< FImg2DRgba32 >( "map"
    , 0u    //binding
    , 0u ); // set
// ...
map.sample(uv);
map.lod(uv,miplevel);
```

SampledImage example:
```cpp
auto map = writer.declSampledImg< FImg2DRgba32 >( "map"
    , 0u    //binding
    , 0u ); // set
auto sampler = writer.declSampler< FImg2DRgba32 >( "samp"
    , 0u    //binding
    , 0u ); // set
auto combined = writer.declLocale( "combined"
    , combine(map, sampler));
// ...
combined.sample(uv);
combined.lod(uv,miplevel);
```

StorageImage example:
```cpp
auto map = writer.declStorageImg< FImg2DRgba32 >( "map"
    , 0u    //binding
    , 0u ); // set
// ...
map.load(coord);
map.store(coord);
```
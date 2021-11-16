The `sdw::ShaderWriter` class exposes all necessary functions to write a
shader.

It includes all of the following:
-   Control statements.
-   Constants declarations.
-   Specialization constants declarations.
-   Combined images and samplers (textures) declarations.
-   Images declarations.
-   Shader input variables declarations.
-   Shader output variables declarations.
-   Local variables declarations.
-   Structure type declarations.
-   Uniform buffer declarations.
-   Storage buffer declarations.

Additionally, `sdw::ShaderWriter` is derived in shader stage specific
classes:
-   `sdw::VertexWriter`
-   `sdw::TessellationControlWriter`
-   `sdw::TessellationEvaluationWriter`
-   `sdw::GeometryWriter`
-   `sdw::FragmentWriter`
-   `sdw::ComputeWriter`

Each one of them exposes the access to its built-in inputs and outputs
(all listed in the header `ShaderWriter/CompositeTypes/Builtins.hpp`).

Example:
```cpp
sdw::FragmentWriter writer;

// Shader inputs
auto mapHdr = writer.declSampledImage< FImg2DRgba32 >( "mapHdr"
    , 0u    //binding
    , 0u ); // set
auto uv = writer.declInput< Vec2 >( "uv"
    , 0u ); // location
auto hdrConfig = writer.declUniformBuffer<>( "HdrConfig"
    , 1u    // binding
    , 0u ); // set
auto uboExposure = hdrConfig.declMember< Float >( "uboExposure" );
auto uboGamma = hdrConfig.declMember< Float >( "uboGamma" );
hdrConfig.end();

// Shader outputs
auto fragOutput = writer.declOutput< Vec4 >( "fragOutput"
    , 0 ); // location

// Helper functions
auto applyGamma = writer.implementFunction< Vec3 >( "applyGamma"
    , [&]( Float const & gamma, Vec3 const & hdr )
    {
        writer.returnStmt( pow( max( hdr, vec3( 0.0_f ) ), vec3( 1.0_f / gamma ) ) );
    }
    , InFloat{ writer, "gamma" }
    , InVec3{ writer, "hdr" } );

// Main
writer.implementMainT< VoidT, VoidT >( [&]( FragmentIn in
    , FragmentOut out )
    {
        auto hdrColor = writer.declLocale( "hdrColor"
            , mapHdr.sample( uv ).rgb() );
        hdrColor *= vec3( uboExposure );
        fragOutput = vec4( applyGamma( uboGamma, hdrColor ), 1.0_f );
    } );
```
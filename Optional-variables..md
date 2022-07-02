ShaderWriter allows you to dclare variables that will be optional, depending on a condition you decide.  
This comes through the `enabled` parameter for each `declXxx` function in `sdw::Writer`, and in all composite types (`sdw::Struct`, `sdw::Ubo`, ...).  
By default, this parameter is set to `true`, but you can set it to a condition on your own, to be able to disable the variable on demand.  
This will result in the variable not being written to the resulting shader, and all operations using it will also be ignored.  

Example:  
```cpp
// Somewhere
bool isHdrEnabled = false;

// Use it in shader writing
sdw::FragmentWriter writer;

// Shader inputs
auto mapHdr = writer.declCombinedImg< FImg2DRgba32 >( "mapHdr"
    , 0u    //binding
    , 0u ); // set
auto uv = writer.declInput< Vec2 >( "uv"
    , 0u ); // location
Ubo hdrConfig{ "HdrConfig"
    , 1u              // binding
    , 0u              // set
    , isHdrEnabled }; // enabled
auto uboExposure = hdrConfig.declMember< Float >( "uboExposure"
    , isHdrEnabled ); // enabled
auto uboGamma = hdrConfig.declMember< Float >( "uboGamma"
    , isHdrEnabled ); // enabled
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
        // The two following lines, depending on a disabled variables,
        // won't be written in the shader
        hdrColor *= vec3( uboExposure );
        hdrColor = vec4( applyGamma( uboGamma, hdrColor ), 1.0_f );
        // This is also why you don't want to write the following,
        // since the full statement will be ignored
        // (resulting in nothing written in fragOuput):
        // fragOutput = vec4( applyGamma( uboGamma, hdrColor ), 1.0_f );
        fragOutput = hdrColor;
    } );
```
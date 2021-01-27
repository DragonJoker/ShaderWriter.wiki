### Introduction  
ShaderWriter allows you to create your own types, to use for example inside an UBO or an SSBO.  
Doing so is not that complex, but a few things need to be done.  
  
Let's say we want to create a `Light` custom type holding a color and an intensity.  
The GLSL code for such a light, and its use as an array inside an UBO would look like this: 
  
```glsl
struct Light
{
    vec3 color;
    float intensity;
};
layout(binding = 0, std140) uniform LightUbo
{
    Light lights[];
};
```
  
### Custom type creation  
The first step is the creation of the custom light type.  
As it is meant to be used as an instance of a shader structure, and to be usable by ShaderWriter, some constraints are necessary:  
- It must inherit from `sdw::StructInstance`. 
- It's constructor must be in the form `MyClass(sdw::ShaderWriter & writer, ast::expr::ExprPtr expr, bool enabled);`. 
- It must implement a copy operator. 
- It must implement a static member function `static ast::type::StructPtr makeType(ast::type::TypesCache & cache);`. 
- It must add a specialization to `sdw::TypeTraits` for our type.  
  
Lets see the declaration of our brand new Light shader structure:  
  
```cpp
#include <ShaderWriter/CompositeTypes/StructInstance.hpp>
#include <ShaderWriter/BaseTypes/Float.hpp>
#include <ShaderWriter/VecTypes/Vec3.hpp>

namespace shader
{
    struct Light
        : public sdw::StructInstance
    {
        // Mandatory members
        Light( sdw::ShaderWriter & writer, ast::expr::ExprPtr expr, bool enabled );
        Light & operator=( Light const & rhs );
        static ast::type::StructPtr makeType( ast::type::TypesCache & cache );

        // Content of the structure
        sdw::Vec3 color;
        sdw::Float intensity;

    private:
        // In order to prevent users to add members to your struct, I advise you to hide those:
        using sdw::StructInstance::getMember;
        using sdw::StructInstance::getMemberArray;
    };

    // Optional macro for parameter types definitions.
    Writer_Parameter( Light );

    // Let's create an enumerator for our custom type (we may need more than one custom type, right ?)
    // This enumeration must continue the values from ast::type::Kind
    enum class TypeName
    {
        eLight = int( ast::type::Kind::eCount ),
    };
}
namespace sdw
{
    // Add the specialization of sdw::TypeTraits, for our type
    template<>
    struct TypeTraits< shader::Light >
    {
        // This is the only struct member needed by ShaderWriter to be able to build and recognize our type.
        static ast::type::Kind constexpr TypeEnum = ast::type::Kind( shader::TypeName::eLight );
    };
}
```
  
Now, we have a valid interface for ShaderWriter, that can be used in your C++ shader code.  
Let's have a look of how to implement that interface:  
   
```cpp
#include <ShaderWriter/BaseTypes/Float.hpp>

namespace shader
{
    Light::Light( ShaderWriter & writer
        , ast::expr::ExprPtr expr
        , bool enabled )
        : StructInstance{ writer, std::move( expr ), enabled }
        , color{ getMember< sdw::Vec3 >( "color" ) }
        , intensity{ getMember< sdw::Float >( "intensity" ) }
    {
    }
```
  
Here the members are initialised, rather simply, using `sdw::StructInstance::getMember` function.  
The constructor must have this form, which is shared with all other `sdw::` types, since ShaderWriter will use it internally to create an instance of our structure.  
  
```cpp
    Light & Light::operator=( Light const & rhs )
    {
        sdw::StructInstance::operator=( rhs );
        return *this;
    }
```
  
A bit more puzzling is the copy operator: it doesn't copy the members, it's rather a mockup for internal use in ShaderWriter.  
  
```cpp
    ast::type::StructPtr Light::makeType( ast::type::TypesCache & cache )
    {
        auto result = cache.getStruct( ast::type::MemoryLayout::eStd140
            , "Light" );

        if ( result->empty() )
        {
            result->declMember( "color", ast::type::Kind::eVec3F );
            result->declMember( "intensity", ast::type::Kind::eFloat );
        }

        return result;
    }
}
```
  
This `makeType` function effectively declares our structure type.  
All types in ShaderWriter are cached, and ShaderWriter will call this function every time an instance of our type is needed.  
Hence we need to check that the struct members don't exist before trying to declare them.  
  
That's all for the structure creation.  
  
### Use inside a Uniform Buffer  
Now, we can use it as an array member of a uniform buffer.  
To do that, we'll simply use sdw::Ubo, and add our structure to it:  
  
```cpp
// First, we need to declare our type:
writer.declType< Light >();
// Then we can declare the Uniform Buffer itself
auto lightsUbo = writer.declUniformBuffer<>( "LightsUbo", 0u /*binding*/, 0u /*set*/, ast::type::MemoryLayout::eStd140 };
// Our light array member of this Uniform Buffer
auto lights = lightsUbo.declStructMember< Light >( "lights", ast::type::UnknownArraySize );
lightsUbo.end();

// ...
// Usage:
fragOutput = lights[0].color * lights[1].intensity;
```
  
### Use inside a Storage Buffer  
Of course, we can use it inside a storage buffer, the same way we did for uniform buffer (using `sdw::ShaderWriter::declShaderStorageBuffer`).  
Additionally, we can use `sdw::ArraySsbo`:  
  
```cpp
// The only thing needed is to declare the ArraySsbo
auto lights = writer.declArrayShaderStorageBuffer< Light >( "LightsSsbo", 0u /*binding*/, 0u /*set*/ );

// ...
// Usage:
fragOutput = lights[0].color * lights[1].intensity;
```
  
Enjoy :D.  

# General technology changes in the obs-atomic-effects fork of OBS

- Introduce results; they are tied to respective params
- Results are passed in a lot like other params **before** draw; they are also fetched back as results **after** draw
- Only one type of result is supported, which is `atomic_uint`. This type enables atomic increments of a counter, which allowed us to build the [Pixel Match Switcher ](https://github.com/HoneyHazard/PixelMatchSwitcher) plugin.
- D3D11: change from `ps_4_0` to `ps_5_0` shader model to support UAV variables
    - :construction: **TODO**: should we do the same for D3D11 vertex shaders?
- OpenGL: change `#version 330` to `#version 460` to support atomic counters

# Outline of the changes
1. [Introducing the atomic counter results](#Introducing-the-atomic-counter-results)
2. [Effects](#Effects)
    - [Effect data structures](#Effect-data-structures)
    - [Parsing the effect code](#Parsing-the-effect-code)
    - [Writing intermediate shaders](#Writing-intermediate-shaders)
    - [Interacting with the effects](#Interacting-with-the-effects)
3. [Parsing the intermediate shaders](#Parsing-the-intermediate-shaders)
4. [Graphics API](#Graphics-API)
5. [libobs-opengl](#libobs-opengl)
    - [gl-subsystem](#gl-subsystem)
    - [gl-shader](#gl-shader)
    - [gl-shaderparser](#gl-shaderparser)
6. [libobs-d3d11](#libobs-d3d11)
    - [d3d11-subsystem](#d3d11-subsystem)
    - [d3d11-shaderprocessor](#d3d11-shaderprocessor)
    - [d3d11-shader](#d3d11-shader)
7. [obs-display](#obs-display)


# Introducing the atomic counter results

- Atomic counters are special variables that allow safe increments (or decrements) of the counter in the parallel shader environment. The [Pixel Match Switcher ](https://github.com/HoneyHazard/PixelMatchSwitcher) plugin for OBS uses this feature of the graphics systems to count matching pixel as image data goes though the plugin's filter. Because the counting is done in the shader it works with great performance on any reasonably modern video card.
- Atomic counters require [special treatment by D3D11](https://docs.microsoft.com/en-us/windows/win32/direct3d12/uav-counters) and [special treatment by OpenGL](https://www.khronos.org/opengl/wiki/Atomic_Counter). They need to reside in specially configured blocks of graphics memory and require highly specialized API to be initialized and used.
- We have selected `atomic_uint` keyword to represent atomic counters being introduced into the OBS effect system. This keyword is also how the counters are represented in GLSL.
- We associate each result with a **layout binding**, that roughly corresponds to a 4-byte-chunk index into these special blocks of memory for either graphics system. Layout binding is presently specified using `layout(...)` syntax [borrowed from OpenGL](https://www.khronos.org/opengl/wiki/Layout_Qualifier_(GLSL)).
- :construction: **TODO**: Each **result**, presently, also has an associated **layout offset**, which, in case of OpenGL, allows a unique binding index to be shared by several variables with differing offsets. This flexibility is presently not utilized, as our utilizations of OpenGL and D3D both require a unique **binding** for each variable for things to work and completely ignore the **offset**. Therefore, it may be wise to drop capturing of this offset information during parsing, and stop propagating it through all the layers shader generation, activation and use
  - Manually controlling the offset gives no tangible benefits for our use of atomic counters.
  - Concept of **offset** makes little sense, if any, for how UAVs is implemented by D3D11.
  - Offsets are not likely to offer foreseeable tangible benefits to anybody seeking to expand the **results** system we have introduced.
- :construction: **TODO**: The ability to manually specify the **layout binding** also offers questionable benefit. Currently, this is required by the OpenGL's `layout(...)` syntax. However, the effect developer already specifies the size
of each variable using the data type (`atomic_uint`, the only one presently supported, always takes up 4 bytes). And if we, reasonably, drop all support for **layout offset**, then we can automatically assign a **binding** index based on the order in which an atomic counter variable has been declared in the effect code. This will make the atomic counters use much more friendlier to effect developers, since the `layout(...)` syntax will not be required at all. Note that the `layout(...)` block will still be required to be present in the final GLSL code if OpenGL system is used.

# Effects

**Effects** provide a cross platform wrappers for GLSL and HLSL shader use. In [OBS effect system](https://obsproject.com/docs/reference-libobs-graphics-effects.html) you specify both vertex and pixel shader behavior in the same effect file.

Roughly speaking, the effect initialization is as follows:
1. Effect file is [parsed](#Parsing-the-effect-code) by the `effect-parser` module, generating data structures for all building blocks of the shaders it needs generate.
2. These building blocks are then used to [write strings](#Writing-intermediate-shaders) that represent intermediate versions of the vertex and pixel shaders for the effect.
3. The intermediate versions of shaders are then parsed by [`shader-parser`](#Parsing-the-intermediate-shaders) module to generate data structures representing the shader functionality
4. Finally, the data structures generated by the **shader-parser** are passed to down to either [`gl-shaderparser`](#gl-shaderparser) or [`d3d11-shaderprocessor`](#d3d11-shaderprocessor) modules to write actual shaders that will do the effect's work.

## Effect data structures

The data structures built for each effect are used to dynamically generate intermediate shader code, and provide mapping of high-level abstractions for effect variables to lower-level abstractions of shader variables. While modifying the effect data structures, we mirror existing abstractions for effect **parameters** and their pathways to shader machinery, as we introduce new abstractions and new pathways for interfacing with program and shader **results**.

### gs_effect [new members]
This struct provides a high level interface for interfacing with effect parameters.
It has an array of parameter data structures called `params`. So we also add a new member `results`, which is an array of  [`gs_effect_result`](#gs_effect_result-new-struct).

### gs_effect_result [new struct]
High level interface for working with a result. Members are:
- `name` result name
- `type` variable type; currently only `GS_SHADER_PARAM_ATOMIC_UINT` is supported
- `cur_val` value that was last retrieved from result.

Analogous to `gs_effect_param`.

### pass_shaderresult [new struct]
Serves as mapping of higher level **effect result** interface [`gs_effect_result`](#gs_effect_result-new-struct) to a lower-level **shader result** interface handle [`gs_sresult_t`](#gs_sresult_t-new-typedef).

Analogous to `pass_shaderparam`.

### gs_effect_pass [added members]
Has handle pointers for vertex and pixel shaders, and an array for mapping **effect params** to **shader params**. These are used later to make passing in of parameter values possible.

So we add `program_results`, which is an array of [`pass_shaderresult`](#pass_shaderresult-new-struct), to also do the mapping of effect results to shader results, and make fetching of the results possible.

## Parsing the effect code

`effect-parser` module has to convert [effect](#Effects) code into data structures that are then used to generate intermediate shader code. Input effect string is tokenized by whitespace, and is then processed, token by token, to build data structures representing individual behavior units of the effect. These are then used to generate intermediate versions of vertex and pixel shaders.

Here the goal was to introduce `atomic_uint` type, and allow layout qualifiers.

:construction: **TODO**: allow use of `atomic_uint` without layout qualifiers.

### ep_param [new members]
This data structure maintains information about individual **parameters** as they are being parsed from the effect code. Since some **parameters** are now also **atomic counter results**, we add information fields to be used with those results:
- `is_result` gets set to `true` for any **parameter** that is also **result**. This will result in [`gs_effect_result`](#gs_effect_result-new-struct) being instantiated for every param marked with this flag.
- `layout_binding` binding index into special memory used by atomic counters
- `layout_offset` binding offset for the index. :construction: **TODO** drop this?

### ep_param_init(...) [modified function]
Assigns fields to [`ep_param`](#ep_param-new-members). Modified to assign the new fields `is_result`, `layout_binding`, and `layout_offset`.

### ep_parse_param(...) [modified function]
Calls [`ep_param_init(...)`](#ep_param_init-modified-function) and makes sure no erroneous symbols follow the param declaration.

Our modifications here are limited propagating `is_result`, `layout_binding`, and `layout_offset` inputs variables to `ep_param_init(...)`.

### ep_parse_layout(...) [new function]
When tokens are signaling beginning of a `layout(...)` block, this function is called to parse the layout syntax in the effect code to obtain values for **layout binding** and **layout offset**. Presently, the **offset** is optional, defaults to `0` (and is not actually utilized! :construction: **TODO**: toss it?), but the **binding** has to specified just like it has to be in GLSL.

### ep_parse_other(...) [modified function]
This function is for parsing anything in the effect code that is **not** whitespace, `struct`, `technique`, or `sampler_state`. It has variables for reacting to `property`, `const`, `type`, and activates functions for parsing `functions`s and `param`s. Our modifications are for handling the `layout(...)` syntax and special handling of the `atomic_uint` type.
- `is_result`, `layout_binding`, and `layout_offset` variables are added
- when a `layout` token is encountered, activates [`ep_parse_layout(...)`](#ep_parse_layout-new-function) to parse the layout and obtain values for `layout_binding` and `layout_offset`.
- when `atomic_uint` type token is encountered, `is_result` variable is set to `true`.
- call to [`ep_parse_param(...)`](#ep_parse_param-modified-function) also passes `is_result`, `layout_binding`, and `layout_offset` variables to the function

## Writing intermediate shaders
After the effect code is parsed into data structures, these data structures are used to generate intermediate shader code for vertex and pixel shaders. The modifications here allow declarations for atomic counters to be properly regenerated

### ep_write_param(...) [modified function]
This function is for generating **param** declarations in the intermediate shader code. We teach it to also write the `layout (...)` block for atomic counter variables, and append a **param** name that is also a **result** to the list of results.
- Receives a pointer `used_results`, which is an array of strings representing names of the **results** used in the effect. If the [`ep_param`](#ep_param-new-members), that is also passed as input, is marked as a **result**, it is appended to `used_results`, which is analogous to the input parameter `used_params` in the same function.
- For an [`ep_param`](#ep_param-new-members) that is of type `atomic_uint`, a `layout(...)` block is written that will precede the variable qualifier (which should be `uniform`). The block will **layout binding** and **layout offset** values from the `ep_param`.

### ep_write_func_param_deps(...), ep_write_func_func_deps(...), ep_write_func(...), ep_makeshaderstring(...) [modified functions]
These functions call each other and other lower level functions as the intermediate shader is being built from the data structures representing it.

They are all modified so that `used_results`, an array of strings representing names of the **results** used in the effect, can make its way to [`ep_write_param(...)`](#ep_write_param-modified-function) function, where it can be updated.

### ep_compile_result(...) [new function]
- Takes as input a name for a **result** and a pointer to an allocated [`gs_effect_result`](#gs_effect_result-new-struct) so its fields can be initialized.
- Finds a corresponding `gs_effect_param` of the same name in the effect's array of **params**, and retains the pointer in `gs_effect_result` being initialized. Because this is all called (and **has** to be called) **after** the **params** are "compiled", the array of **params** is stable and a pointer into that array is safe.
- A string of param/result name is also duplicated into `gs_effect_result`.

### ep_compilepass_shaderresults(...) [new function]
This function is responsible for building mapping between higher level handles of **effect results** and lower level handles of **shader results**.

For every **result name** in the input array of strings `used_results`:
- Fetches a pointer to [`gs_effect_result`](#gs_effect_result-new-struct) from the `effect_parser` that corresponds to the **result name**.
- Finds a pointer/handle of type [`gs_sresult_t`](#gs_sresult_t-new-typedef) from `gs_shader_t` that correspots to the **result name**.
- The mapped pair of handles, represented by [`pass_shaderresult`](#pass_shaderresult-new-struct), is appended to the `pass_results` array, which is passed in by pointer.

Analogous to `ep_compile_pass_shaderparams(...)`.

### ep_compile_pass_shader [modified function]
This function invokes generation of shader strings for either vertex or pixel shader. While doing so, it also generates mapping of **effect parameters** to **shader parameters**, which is used later to make setting of **params** possible.

We need to integrate results into the generation of intermediate shader code. We also need to provide a mapping of **effect results** to **shader results**, very similar to how it is done for **params**, so the **result** retrieval works.

- Add variable `used_results`, which is an array of strings representing names of results used in the shader. `used_results` is updated during the calls to [`ep_makeshaderstring(...)`](#ep_write_func_param_deps-ep_write_func_func_deps-ep_write_func-ep_makeshaderstring-modified-functions).
    - This is analogous to how `used_params` is worked with.
- Obtain a pointer variable `pass_results` of type [`pass_shaderresult`](#pass_shaderresult-new-struct). It is pointing to the data member `program_results` of `ep_pass` pointer, and will be modified in-place to retain the **results** mapping in `ep_pass` data structure
     - Similar to `vertshader_params` and `pixelshader_params` members of `ep_pass`.
- Add a call to [`ep_compilepass_shaderresults(...)`](#ep_compilepass_shaderresults-new-function). `used_results` and `pass_results` variables are passed in. `pass_results` will be updated.
    - Analogous to how `ep_compile_pass_shaderparams(...)` is called.

# Interacting with the effects
In a typical scenario the effect user obtains handles to an effect's **parameters**, and uses those handles to pass the parameters to the effect, so the values can be passed down to the lower level layers and eventually end up in the actual shader machinery.

We have to expand the usage to allow use of the **results**. Similarly to **params**, the user will be able to lookup **result** handles by name. The user will then be able to retrieve result values from the result handles.

The **result** variables are also connected to **param** variables of the same name. `atomic_uint` will require a new type of param that is **not** `int`, and also requires some special care when using it as a parameter.

### gs_effect_get_result_by_name(...) [new function]
Obtains a `gs_eresult_t` pointer by name. This handle can then be used by [`gs_effect_get_atomic_uint_result(...)`](#gs_effect_get_atomic_uint_result-new-function) to obtain an effect result.

Analogous to [`gs_effect_get_param_by_name(...)`](https://obsproject.com/docs/reference-libobs-graphics-effects.html#c.gs_effect_get_param_by_name).

### gs_effect_set_atomic_uint(...) [new function]
This allows you pass a value to an unsigned integer atomic counter in the shader like you would set any other **param**. Nothing new here except the new parameter type that will be used with the `atomic_uint` variable in the effect code. All lower-level details are in other functions.

Analogous to [`gs_effect_set_int(...)`](https://obsproject.com/docs/reference-libobs-graphics-effects.html#c.gs_effect_set_int).

### gs_effect_get_atomic_uint_result(...) [new function]
Given a `gs_eresult_t` pointer/handle, retrieves the value of the `atomic_uint` result after drawing with the effect has finished.

Again, no super low-level stuff here; just some memory copies. Very similar to `gs_effect_set_xyz(...)` functions (where *xyz* is a data type) except we **get** instead of **set** since the results are coming back after the draw, instead of being passed in before the draw.

### effect_setval_inline(...) [modified function]
This is a wrapper for updating effect **parameters** with new values. In addition to some error-checkingm, the functions prevents updating `uniform` data in the shaders when the values given are no different from the current value. (so, no update should be necessary)

We customize the behavior to **always** force updates anytime the parameter type is `GS_SHADER_PARAM_ATOMIC_UINT`. Our atomic counters are both a **param** and a **result**, and are treated a little different from other `uniform`s by the graphics systems. So, we must ensure the value is always passed in to the shaders before every draw, even if we keep sending the same value.

### effect_pass_free(...) [modified function]
This is a cleanup function for [`gs_effect_pass`](#gs_effect_pass-added-members). We modify it to also cleanup the newly introduced `program_results` array.

### effect_free(...) [modified function]
This is a cleanup function for [`gs_effect`](#gs_effect-new-members). We modify it to also cleanup the newly introduced `results` array.

# Parsing the intermediate shaders
Parses the intermediate vertex and pixel shaders generated by the [`effect-parser`](#Parsing-the-effect-code). Data structures are generated to represent the shader behavior. This allows reformatting the intermediate shader into GLSL or HLSL code.

Very similarly to changes done to the effect parsing, we want the intermediate shaders parsing to support the `layout(...)` syntax, extract the **layout binding** and **layout offset** from the block, so the `atomic_uint` use works.

:construction:  **TODO**: all **layout offset** stuff will probably be dropped.

### shader_var [new members]
This struct represents a variable in a shader code. We want results to be special kind of variables, so we add `is_result` field, and we add `layout_binding` and `layout_offset` so that the binding information will be extracted and retained for `atomic_uint` variables.

### shader_var_init_param(...) [modified function]
This function intializes a [`shader_var`](#shader_var-new-members) that was previous allocated, assigning its fields based on function inputs.

We add `is_result`, `layout_binding`, and `layout_offset` as inputs so they are passed down to `shader_var` being initialized.

### sp_parse_layout(...) [new function]
Very similarly to [`ep_parse_layout(...)`](ep_parse_layout-new-function) parses a `layout(...)` block and extracts **layout binding** and **layout offset** from it, by iterating through shader parser tokens.

### sp_parse_param(...) [modified function]
Very similarly to [`ep_parse_param(...)`](#ep_parse_param-modified-function) calls [`shader_var_init_param(...)`](#shader_var_init_param-modified-function) to initialize a [`shader_var`](#shader_var-new-members) and do some error-checking.

Likewise, we add `is_result`, `lo_binding` and `lo_offset` as inputs that get passed down to `shader_var_init_param(...)`.

### sp_parse_other(...) [modified function]
Very similar to [`ep_parse_other(...)``](#ep_parse_other-modified-function) and is responsible for parsing anything in the intermediate shader code that is not whitespace, `struct` or `sampler_state`. Once again, we add features needed to support the **layout** syntax and **results**:
- Local variables `is_result`, `lo_binding`, and `lo_offset` are added.
- `is_result` is set to `true` when a variable of `atomic_uint` type is encountered.
- We add checking for the `layout` keyword and activation of [`sp_parse_layout(...)`](#sp_parse_layout-new-function) when such a token is present. This will obtain values for `lo_binding` and `lo_offset`.
- `is_result`, `lo_binding` and `lo_offset` are passed in to call the modified [`sp_parse_param(...)`](#sp_parse_param-modified-function).

# Graphics API
[`graphics`](https://obsproject.com/docs/reference-libobs-graphics.html) is "an API-independent graphics subsystem wrapper". Many declarations are made here that are defined by either D3D11 or OpenGL submodules.

Here we integrate some new functionality needed to make **results** work.

## New data types

### gs_shader_result [new struct]
This is actually defined by either D3D11 or OpenGL subsystems. It will contain data that either system will need to interact with an actual shader variable associated with the result.
However, the `graphics` code will pass this data around using the [`gs_eresult_t`](#gs_eresult_t-new typedef) typedef wrapper.

See [OpenGL's](#gs_shader_result-libobs-opengl-implementation) and D3D11 implementations of `gs_shader_result`.

### gs_eresult_t [new typedef]
This is a typedef for [`gs_effect_result`](#gs_effect_result-new-struct) so a pointer handle to an **effect result** can be used by modules that don't need knowledge of the graphics internals.

Analogous to `gs_eparam_t`.

### gs_sresult_t [new typedef]
This is a typedef for [`gs_shader_result`](#gs_shader_result-new-struct) so a pointer handle to a **shader result** can be used by modules that don't need knowledge of the shader internals.

Analogous to `gs_sparam_t`.

### gs_shader_param_type [extended enum]
This enum for shader **param** types is extended to include `GS_SHADER_PARAM_ATOMIC_UINT`.

## New function signatures
The following new function signatures will be declared so they can be defined by either OpenGL or D3D11 subsystems. This will allow platform-agnostic effect abstractions to interact with the actual shader machinery of either subsystem.

### gs_shader_get_result_by_name(...) [new function signature]
```C++
gs_sresult_t *(*gs_shader_get_result_by_name)(gs_shader_t *program, const char *name);
```
Fetches a pointer/handle [`gs_sresult_t`](#gs_sresult_t-new-typedef) by name from a shader program.

Analogous to `gs_shader_get_param_by_name(...)`.

### gs_shader_set_atomic_uint(...) [new function signature]
```C++
void (*gs_shader_set_atomic_uint)(gs_sparam_t *param, unsigned int val);
```
Passes an unsigned integer value to the atomic counter variable in the shader represented by the [`gs_sresult_t`](#gs_sresult_t-new-typedef) pointer/handle.

Expands on the existing `gs_shader_set_xyz(...)` function declarations, where *xyz* is a data type.

### gs_shader_get_result(...) [new function signature]
```C++
void (*gs_shader_get_result)(gs_sresult_t *result, struct darray *dst);
```
Copies new result data from the shader into the `dst`, provided a [`gs_sresult_t`](#gs_sresult_t-new-typedef) pointer/handle.

Naming is analogous to `gs_shader_set_val(...)` declaration.

## New and changed functions

### download_results(...) [new function]
This uses the array of mapping pairs [`pass_shaderresult`](#pass_shaderresult-new-struct)
to transfer data from shader result handles [`gs_sresult_t`](#gs_sresult_t-new-typedef) (where new data is available after a technique draw is finished) into the associated [`gs_effect_result`](#gs_effect_result-new-struct), which makes the data available to effect users.

### gs_technique_end_pass(...) [modified function]
This function is doing some cleanup after a technique draw has finished, and it was a convenient place for us to insert a call to [`download_results(...)`](#download_results-new-function).

# libobs-opengl
This module provides implementation of the [Graphics API](#Graphics-API) for the OpenGL graphics system.

We add low-level code to utilize the [atomic counter](#Introducing-the-atomic-counter-results)
feature [available in OpenGL](https://www.khronos.org/opengl/wiki/Atomic_Counter), and add the structure and logic necessary to make the **results** work.

## gl-subsystem
`gl-subsystem.h/.cpp` does many GL-specific implementations of the [Graphics API](#Graphics-API), including GL-specific implementations of the data structure for shader and program **params**.

We will modify and add new data structures here to add support for **results**, with some additions being specific to support `atomic_uint` variables.

### gs_shader_param [new members]
This is the GL-specific implementation for the **shader_param**, that has some low-level details for interacting with the params. In platform-agnostic sections of the code the pointers to `gs_shader_param` are passed around using `gs_sparam_t` handle.

Our concept of a **result** implies being linked with a **param** of the same name, and using `atomic_uint` variable as a **shader param** requires some special handling too. So, we choose this struct to contain low-level data necessary for interacting with the atomic counter **params AND results**, as well as flags that were similarly added to other structures to support **results**.

New members are:
- `is_result` when `true` indicates this **param** also has an associated **result**
- `buffer_id` is the ID of the [OpenGL Buffer Object](https://www.khronos.org/opengl/wiki/Buffer_Object) that will be used to interact with the atomic counter. This will be received by calling [`init_atomic_buffer(...)](#init_atomic_buffer-new-function)
- `layout_binding` in the GL subsystem this represents the index into the indexed target `GL_ATOMIC_COUNTER_BUFFER​`, which is specified by the GL's `layout(...)` block. These blocks are processed while [parsing the intermediate shaders](#Parsing-the-intermediate-shaders).
- `layout_offset` in the GL subsystem we can have multiple atomic counters share the same **layout binding** but have a different offset.
    - ::construction:: **TODO**: We are not utilizing this flexibility of the GL system, and there are no foreseeable advantages to doing so. We always assume the **layout offset**s are `0`, so lets get rid of this variable, too.

### gs_shader_result [libobs-opengl implementation]
This will be our implementation of the **shader result** for the GL subsystem that is accessed in platform-agnostic sections of the code by [`gs_sresult_t`](#gs_sresult_t-new-typedef) pointer handles. Members are:
- `name`: name of the result
- `gs_shader_param`: pointer to [`gs_shader_param`](#gs_shader_param-new-members), which has fields with low-level details for interacting with atomic counter params/results.
- `cur_value` data array where retrieved result data will be stored

### gs_shader [new members]
This is the GL-specific definition for representing an active shader.

We add `results`, which is an array of [`gs_shader_result`](#gs_shader_result-libobs-opengl-implementation).

Our addition is analogous to the existing member `params`, which is an array of [`gs_shader_param`](#gs_shader_param-new-members).

### program_result [new struct]
This just has a pointer [`gs_shader_result`](#gs_shader_result-libobs-opengl-implementation), so a **program result** can be associated with a **shader result**.

Analogous to `program_param`.

### gs_program [new members]
This represents an OpenGL shader program. It has [`gs_shader`](#gs_shader-new members) pointers to a **vertex** and **pixel shader**, as well as an array of `program_param`s.

We add `results`, which is an array of [`program_result`](#program_result-new-struct)s.

## gl-shaderparser
After `shader-parser` has [parsed the intermediate shader code](#Parsing-the-intermediate-shaders) into data structures, `gl-shaderparser` code will generate the final GLSL shader code from these data structures.

Our changes here are for generating code that utilizes the atomic counters feature of OpenGL/GLSL.

### gl_write_var [modified function]
This function writes variable declarations into GLSL, taking into account various qualifiers.

We modify it to also write the `layout(...)` blocks for `atomic_uint`s.

::construction:: **TODO** reimplement without calling `snprintf`?

### gl_shader_buildstring [modified function]
Dispatches other lower-level functions for putting together GLSL code.

We change `#version 330` preprocessor declaration to `#version 460` to support atomic counters.

:construction: **TODO** An alternative to bumping the shader version all the way to 460 is activating the `GL_ARB_shader_atomic_counters` extension. Unfortunately, this seems to be breaking effect compilation for some of the effects that **don't** use the atomic counters. This alternative can still be explored but the cause of effect breakage will need to be further investigated, or a system for activating the extension **only** for the effects that need it would have to be introduced.

## gl-shader
Defines many functions for activating and interacting with a GLSL shader and an OpenGL shader program.

Our changes are for integrating the flow of data for **results**, and introducing the low-level code for activation and interaction specific to [atomic counters](#Introducing-the-atomic-counter-results) (`atomic_uint`).

### gl_add_result(...) [new function]
Instantiates and stores a new result in the `results` array of [`gs_shader`](#gs_shader-new-members). New instance of [`gs_shader_result`](#gs_shader_result-libobs-opengl-implementation) gets a copy of the param/result name, so the corresponding **param** and the **result** can be linked once the array of **params** is stable.

### gl_add_param(...) [modified function]
Initializes a [`gs_shader_param`](#gs_shader_param-new-members) given a [`shader_var`](#shader_var-new-members) as input. Textures get some special treatment here. Once initialized, new instance of `gs_shader_param` is pushed back to the `params` array of [`gs_shader`](#gs_shader-new members).

We modify the function as follows:
- `layout_binding` and `layout_offset` propagate to the new `gs_shader_param` when **param** is of type `GS_SHADER_PARAM_ATOMIC_UINT`.
- `is_result` field of `shader_var` progagates to the new `gs_shader_param`
- in the event `is_result` is true, [`gl_add_result(...)`](#gl_add_result-new-function) is called to instantiate and store a [`gs_shader_result`](#gs_shader_result-libobs-opengl-implementation).

### init_atomic_buffer(...) [new function]
Generates a new [OpenGL Buffer Object](https://www.khronos.org/opengl/wiki/Buffer_Object) of type `GL_ATOMIC_COUNTER_BUFFER`, which will be used for writing to and reading from an atomic counter variable. **Buffer ID** is retained to be stored in [`gs_shader_param`](#gs_shader_param-new-members).

We use `glGenBuffers(...)`, `glBindBuffer(...)`, `glBufferData(...)`, `glBindBuffer(...)`, and `glBindBufferBase(...)` to get the atomic counter buffer initialized.

### gs_shader_set_atomic_uint(...) [libobs-opengl implementation]
Implements [`gs_shader_set_atomic_uint(...)`](#gs_shader_set_atomic_uint-new-function-signature) function signature for the GL subsystem.

Very similar to most of the other `gs_shader_set_xyz(...)` implementations that just copy data into `cur_value` data array of [`gs_shader_param`](#gs_shader_param-new-members).

### gs_shader_get_result_by_name(...) [libobs-opengl implementation]
Implements [`gl_shader_get_result_by_name(...)`](#gs_shader_get_result_by_name-new-function-signature) function signature for the GL subsystem.

Analogous to `gs_shader_get_param_by_name(...)` and just searches for the right **result** with `name` field that matches.

### gs_shader_get_result(...) [libobs-opengl implementation]
Implements [`gs_shader_get_result(...)`](#gs_shader_get_result-new-function-signature) function signature for the GL subsystem.

Just copies data into destination pointer from the `cur_value` data array of [`gs_shader_result`](#gs_shader_result-libobs-opengl-implementation).

### gs_shader_destroy(...) [modified function]
This is a cleanup function for [`gs_shader`](#gs_shader-new members) and we modify it to also cleanup the `results` array of [`gs_shader_result`](#gs_shader_result-libobs-opengl-implementation).

### program_set_param_data(...) [modified function]
This function works on getting **param** values and data into `uniform` variables of GLSL shaders. For most supported data types this means calling `glUniformXyz(...)` function, with some specialized work needed for textures.

The [atomic counter](#Introducing-the-atomic-counter-results) variables are special and we cannot use `glUniformXyz(...)` style functions to set values before draw. When **param** type is `GS_SHADER_PARAM_ATOMIC_UINT` we add another specialization to call `glBindBuffer(...)`, `glBindBufferBase(...)`, `glBufferSubData(...)` to pass the value to the `atomic_uint` variable of interest in the shader.

### assign_program_param(...) [modified function]
This function finds uniform locations of for a given [`gs_shader_param`](#gs_shader_param-new-members) by calling `glGetUniformLocation(...)` with the **param**'s name, and then pushes the given **shader param** to the `params` array of [`gs_program`](#gs_program-new-members).

Because the mechanisms used for initializing and using the atomic counters are different from regular `uniform`s, we modify the function to skip finding and assigning a uniform location anytime **param**'s type is `GS_SHADER_PARAM_ATOMIC_UINT`.

### assign_program_shader_results(...) [new function]
This function works on connecting each constructed [`gs_shader_result`](#gs_shader_result-libobs-opengl-implementation) with its respective [`gs_shader_param`](#gs_shader_param-new-members). It also adds a new [`program_result`](#program_result-new-struct) linked with the **shader result**, and pushes it to `results` array of [`gs_program`](#gs_program-new-members).

### assign_program_results(...) [new function]
This function calls [`assign_program_shader_results(...)`](#assign_program_shader_results-new-function) for both **vertex** and **pixel** shaders of [`gs_program`](#gs_program-new-members).

Analogous to `assign_program_params(...)`.

### gs_program_create(...) [modified function]
After GLSL shaders were compiled this function creates a new shader program, attaches the shaders to the program, and links it.

After linking it calls `assign_program_params(...)`, and `assign_program_attribs(...)`, so we also add a call to [`assign_program_results(...)`](#assign_program_results-new-function).

### gs_program_destroy(...) [modified function]
This is a cleanup function for [`gs_program`](#gs_program-new-members) and we modify it to also destroy the `results` array containing [`program_result`](#program_result-new-struct)s.

# libobs-d3d11

## d3d11-subsystem
- gs_shader
    - introduced UAV buffers and data arrays
	- UpdateParams also updates UAV data for atomic uints
- gs_shader_param:
    - layoutBinding, layoutOffset, isResult
- gs_shader_result:
    - param = pointer to param
	- curValue vector
- device_draw
	- downloads results after draw
    - TODO: does it need try/catch when downloading results?

## d3d11-shaderprocessor
- ShaderProcessor::ReplaceLayout
    - uses binding; does NOT use offset
- introduced UAV buffer and mapping system (uses binding)

## d3d11-shader
- gs_pixel_shader
	- using ps_5_0 shader model to support UAV variables
	- TODO: should gs_vertex shader also support UAV?
- BuildUavBuffer
    - uses binding, does NOT use offset
- gs_shader_set_atomic_uint: similar to others

# obs-display
- resizing of display causes an error when gs_resize is called and UAV is involved, so...
- obs_display_init
	- store a copy of gs_init_data in init_data member
- render_display_begin
	- if size is changing, destroy a swap chain and reinitialize the swap chain, instead of calling gs_resize

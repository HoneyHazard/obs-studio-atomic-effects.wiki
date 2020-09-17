# General technology changes in the obs-atomic-effects fork of OBS

- Introduce results; they are tied to respective params
- Results are passed in a lot like other params BEFORE draw; they are also fetched back as results AFTER draw
- Only one type of result is supported, which is `atomic_uint32`. This type enables atomic increments of a counter, which allowed us to build the [Pixel Match Switcher ](https://github.com/HoneyHazard/PixelMatchSwitcher) plugin.
- D3D11: change from `ps_4_0` to `ps_5_0` shader model to support UAV variables
    - :construction: **TODO**: should we do the same for D3D11 vertex shaders?
- OpenGL: change `#version 330` to `#version 460` to support atomic counters

# Introducing the atomic counter results

- Atomic counters require [special treatment by D3D11](https://docs.microsoft.com/en-us/windows/win32/direct3d12/uav-counters) and [special treatment by OpenGL](https://www.khronos.org/opengl/wiki/Atomic_Counter). They need to reside in specially configured blocks of graphics memory and require highly specialized API to be initialized and used.
- We have selected `atomic_uint` keyword to represent atomic counters being introduced into the OBS effect system. This keyword is also how the counters are represented in GLSL.
- We associate each result with a **layout binding**, that roughly corresponds to a 4-byte-chunk index into these special blocks of memory for either graphics system. Layout binding is presently specified using `layout(...)` syntax [borrowed from OpenGL](https://www.khronos.org/opengl/wiki/Layout_Qualifier_(GLSL)).
- :construction: **TODO**: Each **result**, presently, also has an associated **layout offset**, which, in case of OpenGL, allows a unique binding index to be shared by several variables with differing offsets. This flexibility is presently not utilized, as our utilizations of OpenGL and D3D both require a unique **binding** for each variable for things to work and completely ignore the **offset**. Therefore, it may be wise to drop capturing of this offset information during parsing, and stop propagating it through all the layers shader generation, activation and use
  - Manually controlling the offset gives no tangible benefits for our use of atomic counters.
  - Concept of **offset** makes little sense, if any, for how UAVs is implemented by D3D11.
  - Offsets are not likely to offer foreseeable tangible benefits to anybody seeking to expand the **results** system we have introduced.
- :construction: **TODO**: The ability to manually specify the **layout binding** also offers questionable benefit. Currently, this is required by the OpenGL's `layout(...)` syntax. However, the effect developer already specifies the size
of each variable using the data type (`atomic_uint`, the only one presently supported, always takes up 4 bytes). And if we, reasonably, drop all support for **layout offset**, then we can automatically assign a **binding** index based on the order in which an atomic counter variable has been declared in the effect code. This will make the atomic counters use much more friendlier to effect developers, since the `layout(...)` syntax will not be required at all.

# Effects

**Effects** provide a cross platform wrappers for GLSL and HLSL shader use. In OBS effect system you specify both vertex and pixel shader behavior in the same effect file. The data structures built for each effect will be used to dynamically generate actual shader code, and will provide mapping of high-level handles for effect variables to low-level handles of actual shader variables.
We mirror existing abstractions for effect parameters and their pathways to actual shader machinery, as we introduce new abtractions and new pathways for interfacing with program and shader **results**.

### gs_effect [new members]
This struct provides a high level interface for interfacing with effect parameters.
It has an array of parameter data structures, so we also add an array of `gs_effect_result`.

### gs_effect_result [new struct]
High level interface for interfacing with a result. Analogous to `gs_effect_param`.

Members are:
- `name` result name
- `type` variable type; currently only `GS_SHADER_PARAM_ATOMIC_UINT` is supported
- `cur_val` value that was last retrieved from result

### pass_shaderresult [new struct]
Serves as mapping of high level result interface `gs_effect_result` to lower-level shader result interface handle `gs_sresult_t`. Analogous to `pass_shaderparam`.

### gs_effect_pass [added members]
Has handle pointers for vertex and pixel shaders, and an array for mapping effect
params to shader params. So we add `program_results`, which is an array of [`pass_shaderresult`](#pass_shaderresult-new-struct), to also do the mapping of effect results to shader results.

# effect-parser

Effect parser has to convert effect code into data structures that are then
used to generate GLSL or HSLS code. Input effect string is tokenized by whitespace, and is then processed, token by token, to build data structures representing individual behavior units of the effect. These are then used to generate graphics-system-specific shader code,

Here the goal was to introduce `atomic_uint` type, and allow layout qualifiers.

:construction: **TODO**: allow use of `atomic_uint` without layout qualifiers.

### ep_param [new members]
This data structure maintains information about individual **parameters** as they are being parsed from the effect code. Since some **parameters** are now also **atomic counter results**, we add information fields to be used with those results:
- `is_result` gets set to `true` for any **parameter** that is also **result**. This will result in `gs_effect_result` being instantiated for every param marked with this flag.
- `layout_binding` binding index into special memory used by atomic counters
- `layout_offset` binding offset for the index. :construction: **TODO** drop this?

### ep_parse_layout(...) [new function]
When tokens are signaling beginning of a `layout(...)` block, this function is called to parse the layout syntax to obtain the **layout binding** and **layout offset**. Presently, the **offset** is optional but the **binding** has to specified.

### ep_parse_param(...) [modified function]
  	- is_result, layout_binding, layout_offset


  - ep_param_init()
  	- is_result, layout_binding, layout_offset
  - ep_parse_other()
  	- is_result, layout_binding, layout_offset
  	- calls ep_parse_layout() if token is a layout
  	- set is_result to true when token is atomic_uint
  	- calls ep_parse_param
  - ep_write_param
  	- add array of strings used_results
  	- builds layout_str for atomic_uint params
  	    - TODO: can be done without snprintf?
  	- if param->is_result -> add to used_results array of strings
  - ep_write_func_param_deps, ep_write_func_func_deps, ep_write_func, ep_makeshaderstring
  	- add array of strings used_results
  	- used_results gets passed down to ep_write_param
  - ep_compile_result
  	- finds corresponding param in params, builds gs_effect_result that holds the same name
  - ep_compilepass_shaderresults
  	- input: effect_parser, used_results array
  	- builds mapping of shader result to effect results in pass_results array
  - ep_compile_pass_shader
  	- add used_results
  	- pass_results initialized to pass->program_results.da
  	- add a call to ep_compilepass_shaderresults, used_results and pass_results passed in


# libobs-d3d11

d3d11-shaderprocessor:
- ShaderProcessor::ReplaceLayout
    - uses binding; does NOT use offset
- introduced UAV buffer and mapping system (uses binding)

d3d11-shader:
- gs_pixel_shader
	- using ps_5_0 shader model to support UAV variables
	- TODO: should gs_vertex shader also support UAV?
- BuildUavBuffer
    - uses binding, does NOT use offset
- gs_shader_set_atomic_uint: similar to others
- gs_shader_get_atomic_uint: returns value from curValue array of gs_sparam_t

d3d11-subsystem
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

gl-shader
- gl_add_param:
    - takes as input shader_var*
	- if param type is GS_SHADER_PARAM_ATOMIC_UINT saves layout binding and offset
	- if param.is_result call gl_add_result
- gl_add_result:
    - adds result that knows the name of the param
	- describe what happens later
- init_atomic_buffer:
    - uses binding; does NOT use offset
	- assigns buffer_id uses by gs_shader_param
- gs_shader_set_atomic_uint (similar to regular params)
- gs_shader_get_atomic_uint: returns value from curValue array of gs_sparam_t
- program_set_param_data (when atomic_uint)
    - glBindBuffer, glBindBufferBase, glBufferSubData to interact with GL_ATOMIC_COUNTER_BUFFER
- assign_program_param
	- skips fetching of the uniform location for atomic uint; everything else unchanged
- assign_program_shader_results
    - for each result, finds its parameters by name
- assign_program_results
	- calls assign_program_shader_results for vertex and fragment shader
- gs_program_create
	- also calls assign_program_results
- gs_program_destroy
	- also frees up results
- gs_shader_destroy
    - also destroyes results after params
- gs_shader_get_result
    - copies from cur_value array of gs_sresult_t into darray *dst

gl-shaderparser
- gl_write_var (for atomic_uint)
    - writes layout sent ence, incl. binding AND offset
	- TODO: reimplement without snprintf
- gl_shader_buildstring
    - change #version 330 to #version 460 to support atomic counters
	- TODO: evaluate alternative
	  dstr_copy(&glsp->gl_string,
                "#extension GL_ARB_shader_atomic_counters : enable\n\n");
	  but this is creates compile bugs for shaders that don't need atomic uint

gl-subsystem
- gs_shader_param:
    - buffer_id
	- layout_binding, layout_offset, is_result
- gs_shader_result
     - stores a copy of result/param name + cur_value array
- gs_shader
	 - has an array of results
- program_result
	 - a pointer to gs_shader_result and that's it
	 - also has an array of program_results
- gs_program




- download_results
	- input: results = gs_effect_result-to-gs_sresult_t mapping
	- uses eresult-to-sresult mapping to fetch result data
- gs_technique_end_pass
	- add call to download_results
- gs_effect_get_result_by_name
	- looks up gs_effect_result* by name
- effect_setval_inline
	- param value always updated for GS_SHADER_PARAM_ATOMIC_UINT
- gs_effect_set_atomic_uint
	- similar to others; just sets data
- gs_effect_get_atomic_uint_result
	- input: result is gs_erestult_t*
	- fetch and return value from the eresult
- effect_pass_free
	- also frees the program_results array
- effect_free
	- also frees the results array

graphics_import, graphics-internal.h, graphics
- gs_sresult_t *(*gs_shader_get_result_by_name)(gs_shader_t *program, const char *name);
- void (*gs_shader_set_atomic_uint)(gs_sparam_t *param, unsigned int val);
- void (*gs_shader_get_result)(gs_sresult_t *result, struct darray *dst);
- unsigned int (*gs_shader_get_atomic_uint)(gs_sparam_t *param);

graphics
- gs_sresult_t -> gs_shader_result, gs_eresult_t -> gs_effect_result
- GS_SHADER_PARAM_ATOMIC_UINT added to gs_shader_param_type
- gs_effect_get_result_by_idx
- gs_effect_get_result_by_name
- void gs_effect_set_atomic_uint(gs_eparam_t *param, unsigned int val)
- unsigned int gs_effect_get_atomic_uint_result(gs_eresult_t *result);

shader-parser
- shader_var
	- add members: is_result, layout_binding, layout_offset
- shader_var_init_param
	- add params: is_result, layout_binding, layout_offset; set to members
- sp_parse_layout
	- input: shader_parsers*
	- output: unsigned int* binding and unsigned int* offset
- sp_parse_param
	- add inputs: is_result, lo_binding, lo_offset
	- pass those down to shader_var_init_param
- sp_parse_other
	- add vars: is_result, lo_binding, lo_offset
	- these are passed down to sp_parse_param
	- calls sp_parse_layout when token is "layout"
	- set is_result to true when type is "atomic_uint"

obs-display
- resizing of display causes an error when gs_resize is called and UAV is involved, so...
- obs_display_init
	- store a copy of gs_init_data in init_data member
- render_display_begin
	- if size is changing, destroy a swap chain and reinitialize the swap chain, instead of calling gs_resize

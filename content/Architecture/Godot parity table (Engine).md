---
title: "Godot parity table (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-26"
modified: "2026-12-29"
---

What the Engine has of each Godot technique, one row each. The rule is in [[Godot-derived code (Engine)#One to one|One to one]]: a module is ported whole, and a row may stay missing only if the owner excluded it, with a reason. The table started on 26 December 2026 from RunicEngine's branch stage-a-part-2 (commit 225572a) and Godot 4.8-stable (6b1d992). The package that ports a technique updates its row in the same change; a technique found in a ported Godot file that has no row gets one.

**Status:** Ported (Godot's implementation, whole), Partial (what is missing is named), Missing, Later (planned, not now), Excluded (by the owner). "From 4.7.2" means slice 14a still brings its 4.8 changes. The Runic files of the first table are under `Engine/Presentation/Renderer/Source/`.

### 3D renderer

| Technique | Godot 4.8 file | Runic file | Status | Slice |
| :---- | :---- | :---- | :---- | :---- |
| Rendering device: buffers, textures, pipelines, draw, compute and ray tracing lists, screens, frames in flight, transfer workers, local devices, the shader and pipeline caches | `servers/rendering/rendering_device.cpp`, `servers/rendering/rendering_device.h` | `Device/RenderingDevice.cpp`, `Device/RenderDevice.cpp`, `Public/RenderDevice.hpp` | Ported (REN-6 checkpoint 1, step 3): Godot's whole class, its public API one to one behind `RenderDevice`; the script bindings (`_bind_methods`, the `RD*` wrappers) are left behind, as Runic has no scripting of the device; Godot's bugs are kept (listed in the Renderer's contract) | 2, 14b |
| Device formats, enums and states (every data format, its sizes and blocks, the stages, uniform types, primitives, stencil, logic and blend operations, limits, features) | `servers/rendering/rendering_device_commons.cpp` | `Device/DeviceCommons.cpp`, `Public/RenderDeviceTypes.hpp` | Ported (REN-6 checkpoint 1, step 1; since step 3 the device takes the pipeline states and makes every uniform type, and the shader container's reflection fills `ShaderUniform` and `ShaderReflection`) | 14b |
| Render graph | `servers/rendering/rendering_device_graph.cpp` | `Device/RenderGraph.cpp` | Ported (REN-6 checkpoint 1, step 3): whole (texture slices, discardable attachments, secondary command buffers on Core's worker pool, ray tracing, timestamps, driver callbacks, workarounds), with one Runic change: every reader of a write carries the write's barrier (Phase A's EDT-1 fix; Godot 4.8 gives it to the first reader only, and a later reader can sort ahead of it) | 2, 14b |
| Vulkan driver, whole: the device and its extensions, memory, buffers (dynamic and persistent too), textures and shared slices, samplers (immutable too), vertex formats, barriers, fences, semaphores, queues and pools, swap chains, shaders, uniform sets and linear pools, transfers, render passes and subpasses, pipelines and their cache and statistics, compute, timestamps, labels, breadcrumbs and the device fault report | `drivers/vulkan/rendering_device_driver_vulkan.cpp`, `drivers/vulkan/rendering_context_driver_vulkan.cpp`, `drivers/vulkan/vulkan_hooks.cpp`, `drivers/vulkan/godot_vulkan.h` | `Drivers/Vulkan/VulkanDriver.cpp`, `Drivers/Vulkan/VulkanContext.cpp`, `Drivers/Vulkan/VulkanHooks.cpp` | Ported (REN-6 checkpoint 1, step 2). Godot's two patches to VMA (lazily allocated bytes, the AMD integrated-GPU allocation count) are reproduced through VMA's public interface; Android's Swappy and pre-rotation stay Godot's no-ops off Android; a device without a window asks for no surface extensions | 2, 14b |
| Ray tracing on the device (acceleration structures, pipelines) | `servers/rendering/rendering_device.cpp`, `drivers/vulkan/rendering_device_driver_vulkan.cpp` | `Device/RenderingDevice.cpp`, `Drivers/Vulkan/VulkanDriver.cpp` | Partial: the driver's (step 2) and the device's API (step 3: acceleration structures and their builds, ray tracing pipelines and lists, shader binding tables) are ported; no renderer effect traces rays yet (later REN-6 checkpoints) | 14b |
| Driver interface and context: every driver method, its structures and trait defaults; devices, surfaces, the driver's creation | `servers/rendering/rendering_device_driver.cpp`, `servers/rendering/rendering_context_driver.cpp` | `Device/DeviceDriver.cpp`, `Device/ContextDriver.cpp` | Ported (REN-6 checkpoint 1, step 2) | 14b |
| Uniform set cache: sets keyed by shader, set and uniforms, dropped when what they use is freed | `servers/rendering/renderer_rd/uniform_set_cache_rd.cpp` | `Storage/UniformSetCacheRd.cpp` | Ported (REN-6 checkpoint 1, step 3; brought forward from step 5, since the device's texture replacement calls it): without Godot's singleton, the cache registers itself with its device | 14b |
| Framebuffer cache: framebuffers keyed by their textures, views and passes, dropped when a texture they use is freed | `servers/rendering/renderer_rd/framebuffer_cache_rd.cpp` | `Storage/FramebufferCacheRd.cpp` | Ported (REN-6 checkpoint 1, step 5): without Godot's singleton, each entry names its cache; Godot's pass hash skips the input attachments, kept | 14b |
| Pipeline cache: one shader's render pipelines per vertex format, framebuffer format, wireframe, pass and boolean specialization | `servers/rendering/renderer_rd/pipeline_cache_rd.cpp` | `Storage/PipelineCacheRd.cpp` | Ported (REN-6 checkpoint 1, step 5): `Setup` takes the device | 14b |
| Instance dependencies: an instance hears of a change or deletion of the mesh, material or skeleton it uses | `servers/rendering/storage/utilities.cpp` | `Storage/RendererUtilities.cpp` | Ported (REN-6 checkpoint 1, step 5): `Dependency` and `DependencyTracker`; the scene's instances use them from checkpoint 2 | 14b |
| CPU-written buffers per frame and the shader library interface | `servers/rendering/multi_uma_buffer.h`, `servers/rendering/rendering_shader_library.h` | `Device/MultiUmaBuffer.hpp`, `Device/RenderingShaderLibrary.hpp` | Ported (REN-6 checkpoint 1, step 3) | 14b |
| Shader include database | `servers/rendering/shader_include_db.cpp` | `Shaders/ShaderIncludeDb.cpp` | Ported (REN-6 checkpoint 1, step 3): one registry per process, as Godot's static map | 14b |
| Shader container: a shader's reflection and SPIR-V in Godot's container, to and from bytes, compressed with smol-v and zstd, specialized by re-spirv | `servers/rendering/rendering_shader_container.cpp`, `drivers/vulkan/rendering_shader_container_vulkan.cpp` | `Device/ShaderContainer.cpp`, `Drivers/Vulkan/VulkanShaderContainer.cpp` | Ported (REN-6 checkpoint 1, step 2); the device still keeps slice 2's reflection (`Shaders/ShaderReflection.cpp`) for its own layout until step 3 | 2, 14b |
| Shader language, preprocessor, compiler | `servers/rendering/shader_language.cpp`, `servers/rendering/shader_preprocessor.cpp`, `servers/rendering/shader_compiler.cpp` | `Shaders/ShaderLanguage.cpp`, `Shaders/ShaderPreprocessor.cpp`, `Shaders/ShaderCompiler.cpp` | Ported (on 4.8 since REN-14; the editor's side since REN-6 checkpoint 1, step 4: the preprocessor's two entry points, the code completion and call hints with Godot's `EditorLanguage` types, in development builds, and Godot's nine preprocessor tests; the global shader uniforms' types read from the material storage and the shading language's three Variant helpers on Runic's typed shader value since step 5, part 5): Godot's bugs kept | 3, 14b |
| Shader variants and their cache on disk | `servers/rendering/renderer_rd/shader_rd.cpp`, `glsl_builders.py` | `Shaders/ShaderRd.cpp`, `Shaders/ShaderTemplate.cpp` | Ported (REN-6 checkpoint 1, step 4): whole (variants and groups, each version's groups compiled as group tasks on Core's worker pool, placeholders for a group not enabled, the cache on disk in Godot's format and its SHA-256 and SHA-1 names, the native source code), with the part of Godot's build that reads a `.glsl` file run when a shader is made; the compressed code of Godot's generated headers is not taken, since Runic embeds its `.glsl` files as text | 3, 14b |
| Ubershaders and background pipeline compiles | `servers/rendering/renderer_rd/pipeline_hash_map_rd.h`, `servers/rendering/renderer_rd/forward_clustered/scene_shader_forward_clustered.cpp` | — | Missing | 14b |
| Global and per-instance shader uniforms | `servers/rendering/renderer_rd/storage_rd/material_storage.cpp`, `servers/rendering/instance_uniforms.cpp` | — | Missing | 14b |
| Material storage: shaders, materials, next pass and priority, samplers, the global and instance shader uniforms, the texture blit's data; alpha scissor | `servers/rendering/renderer_rd/storage_rd/material_storage.cpp`, `servers/rendering/storage/material_storage.h`, `servers/rendering/instance_uniforms.cpp`, `servers/rendering/storage/variant_converters.h`, `servers/rendering/renderer_rd/shaders/tex_blit.glsl` | `Storage/MaterialStorage.cpp`, `Storage/RendererMaterialStorage.hpp`, `Storage/InstanceUniforms.cpp`, `Storage/VariantConverters.hpp`, `Shaders/Scene/tex_blit.glsl` | Partial: the storage is Godot's whole since REN-6 checkpoint 1, step 5, part 5 (texture streaming's feedback named for checkpoint 6), with the texture blit and a drawable texture's blit; the forward renderer's next-pass and alpha-scissor path come with its port (step 6); Godot's bugs kept | 4, 14b |
| Standard material generator | `scene/resources/material.cpp` | `Scene/DebugLayerRenderer.cpp` | Partial: only the gizmo and label materials | 5, 14b |
| Texture storage: the default textures and placeholders, canvas textures, 2D, layered and 3D textures, proxies, drawables, textures over device textures and native images, Godot's format tables | `servers/rendering/renderer_rd/storage_rd/texture_storage.cpp`, `servers/rendering/storage/texture_storage.h` | `Storage/TextureStorage.cpp`, `Storage/RendererTextureStorage.hpp` | Ported (REN-6 checkpoint 1, step 5, part 3): whole but for what later steps bring, each named in place (the canvas texture info and the drawables' blit and material with the material storage, part 5; the drawables' mipmaps with the copy effects, checkpoint 5; the area light atlas's update, checkpoint 3; decals, checkpoint 6); Godot's bugs kept | 4, 14b |
| Render targets: the color and its views, 2D MSAA and its resolve, clear requests, overrides and their slices, the back buffer, the settings, the SDF's rect and dummy texture | `servers/rendering/renderer_rd/storage_rd/texture_storage.cpp`, `servers/rendering/storage/texture_storage.h`, `servers/rendering/renderer_rd/storage_rd/render_scene_buffers_rd.cpp` (the MSAA helpers) | `Storage/TextureStorage.cpp`, `Storage/RendererTextureStorage.hpp`, `Storage/RenderSceneBuffersRd.cpp` | Ported (REN-6 checkpoint 1, step 5, part 4): whole but for what later steps bring, each named in place (the SDF's allocation, framebuffer and processing with the canvas's SDF shader, REN-7; the back buffer's copy, clear and mipmaps with the copy effects, checkpoint 5); the render buffers' MSAA helpers came forward from part 7; Godot's bugs kept | 4, 14b |
| Color and its sRGB to linear conversion | `core/math/color.h`, `core/math/color.cpp` | `Renderer/Public/Color.hpp`, `Scene/SceneMath.hpp` | Partial: Godot's Color as the Renderer's type where a value tells a color from a vector (REN-6 checkpoint 1, step 5, part 5: its components, constructors, comparison, `hex` and `srgb_to_linear` in Godot's arithmetic, since part 4); the device's clear colors and the texture storage keep `Math::Vec4` | 4, 14b |
| Texture streaming by mip level | `modules/texture_streaming/texture_streaming.cpp`, `servers/rendering/renderer_rd/storage_rd/texture_storage.cpp` | — | Missing (new in 4.8) | 14b |
| Mesh storage | `servers/rendering/renderer_rd/storage_rd/mesh_storage.cpp` | `Storage/MeshStorage.cpp` | Partial: no LODs, blend shapes, skeletons or multimesh | 4, 14b |
| Frustum culling of the camera and the sun | `servers/rendering/renderer_scene_cull.cpp` | `Scene/SceneCull.cpp` | Partial: a loop over every instance, one orthogonal shadow | 4, 14b |
| BVH, geometry and volumes, with pairing | `core/math/dynamic_bvh.cpp`, `servers/rendering/renderer_scene_cull.cpp` | — | Missing | 14b |
| Culling on worker threads | `servers/rendering/renderer_scene_cull.cpp` | — | Missing | 14b |
| Occlusion culling | `modules/raycast/raycast_occlusion_cull.cpp`, `servers/rendering/renderer_scene_occlusion_cull.cpp` | — | Missing | 14b |
| Visibility ranges with fade | `servers/rendering/renderer_scene_cull.cpp` | — | Missing | 14b |
| Mesh LOD by screen size | `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp` | — | Missing | 14b |
| Instancing of repeated elements; multimesh | `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp`, `servers/rendering/renderer_rd/storage_rd/mesh_storage.cpp` | — | Missing | 14b |
| Light culler for shadow casters | `servers/rendering/rendering_light_culler.cpp` | — | Missing | 14b |
| Forward+ passes: depth prepass, opaque, alpha | `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp` | `Scene/RenderForwardClustered.cpp` | Ported (on 4.8 since REN-14) | 4, 14a |
| Light clusters | `servers/rendering/renderer_rd/cluster_builder_rd.cpp` | — | Missing: an empty cluster is bound | 14b |
| Directional light with one shadow | `servers/rendering/renderer_rd/storage_rd/light_storage.cpp` | `Scene/RenderForwardClustered.cpp` | Ported (on 4.8 since REN-14) | 4, 14a |
| Directional shadow splits (2 and 4) | `servers/rendering/renderer_rd/storage_rd/light_storage.cpp`, `servers/rendering/renderer_scene_cull.cpp` | — | Missing | 14b |
| Omni, spot and area lights with their shadow atlas | `servers/rendering/renderer_rd/storage_rd/light_storage.cpp` | — | Missing | 14b |
| Soft shadows, light projectors | `servers/rendering/renderer_rd/storage_rd/light_storage.cpp`, `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp` | — | Missing | 14b |
| Screen-space contact shadows | `servers/rendering/renderer_rd/effects/ss_effects.cpp` | — | Missing (new in 4.8) | 14b |
| Sky and its reflections | `servers/rendering/renderer_rd/environment/sky.cpp` | — | Missing | 14b |
| Fog and volumetric fog | `servers/rendering/renderer_rd/environment/fog.cpp` | — | Missing | 14b |
| SDFGI and VoxelGI | `servers/rendering/renderer_rd/environment/gi.cpp` | — | Missing | 14b |
| Drawing baked lightmaps (the bake is separate) | `servers/rendering/renderer_rd/storage_rd/light_storage.cpp`, `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp` | — | Missing | 14b |
| Lightmapper | `modules/lightmapper_rd/lightmapper_rd.cpp` | — | Later: when interiors need it | 77+ |
| SSAO, SSIL, SSR, subsurface scattering | `servers/rendering/renderer_rd/effects/ss_effects.cpp` | — | Missing | 14b |
| Multi-bounce ambient occlusion | `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp` | — | Missing (new in 4.8) | 14b |
| Glow and auto exposure | `servers/rendering/renderer_rd/effects/copy_effects.cpp`, `servers/rendering/renderer_rd/effects/luminance.cpp` | — | Missing | 14b |
| Tonemapping | `servers/rendering/renderer_rd/effects/tone_mapper.cpp` | `Scene/RenderForwardClustered.cpp` | Partial: the linear tonemapper only | 4, 14b |
| Depth of field | `servers/rendering/renderer_rd/effects/bokeh_dof.cpp` | — | Missing | 14b |
| MSAA and resolve | `servers/rendering/renderer_rd/effects/resolve.cpp` | — | Missing | 14b |
| SMAA, TAA, motion vectors | `servers/rendering/renderer_rd/effects/smaa.cpp`, `servers/rendering/renderer_rd/effects/taa.cpp`, `servers/rendering/renderer_rd/effects/motion_vectors_store.cpp` | — | Missing | 14b |
| FSR 1 and FSR 2 | `servers/rendering/renderer_rd/effects/fsr.cpp`, `servers/rendering/renderer_rd/effects/fsr2.cpp` | — | Missing | 14b |
| Variable rate shading from a texture | `servers/rendering/renderer_rd/effects/vrs.cpp` | — | Missing | 14b |
| Decals | `servers/rendering/renderer_rd/storage_rd/texture_storage.cpp` | — | Missing | 14b |
| Reflection probes | `servers/rendering/renderer_rd/storage_rd/light_storage.cpp` | — | Missing | 14b |
| Particles and their material | `servers/rendering/renderer_rd/storage_rd/particles_storage.cpp`, `scene/resources/particle_process_material.cpp` | — | Missing | 14b |
| Trails (Trail3D's mesh) | `scene/3d/trail_3d.cpp` | — | Missing (new in 4.8) | 14b |
| Viewport settings: scaling, LOD threshold, occlusion | `servers/rendering/renderer_viewport.cpp` | — | Missing | 14b |
| Compositor effects | `servers/rendering/storage/compositor_storage.cpp` | — | Missing | 14b |
| View modes | `servers/rendering/rendering_server_enums.h` | `Scene/DebugLayerRenderer.cpp` | Partial: normal, unshaded, wireframe and overdraw | 5, 14b |
| Mobile renderer | `servers/rendering/renderer_rd/forward_mobile/render_forward_mobile.cpp` | — | Excluded: desktop only | — |
| Compatibility renderer | `drivers/gles3/rasterizer_gles3.cpp` | — | Excluded: desktop only, on Vulkan | — |
| XR: multiview, foveation | `servers/rendering/renderer_viewport.cpp`, `modules/openxr/openxr_api.cpp` | — | Excluded: desktop only | — |
| VisualShader | `modules/visual_shader/register_types.cpp` | — | Excluded: materials are edited as shader text | — |
| Metal, MetalFX and Direct3D 12 | `drivers/metal/rendering_device_driver_metal.cpp`, `servers/rendering/renderer_rd/effects/metal_fx.cpp`, `drivers/d3d12/rendering_device_driver_d3d12.cpp` | — | Later: with those platforms | 77+ |

### Canvas, text, audio and animation

| Technique | Godot 4.8 file | Runic file | Status | Slice |
| :---- | :---- | :---- | :---- | :---- |
| Canvas culling and batching | `servers/rendering/renderer_canvas_cull.cpp`, `servers/rendering/renderer_rd/renderer_canvas_render_rd.cpp` | — | Missing | 14b |
| 2D lights, shadows and SDF | `servers/rendering/renderer_rd/renderer_canvas_render_rd.cpp` | — | Missing | 14b |
| TextServer Advanced: shaping, bidirectional text, fallback, MSDF | `modules/text_server_adv/text_server_adv.cpp`, `servers/text/text_server.cpp` | — | Missing | 14b |
| TranslationServer | `core/string/translation_server.cpp` | — | Missing | 14b |
| AudioServer, buses, resampling | `servers/audio/audio_server.cpp`, `servers/audio/audio_rb_resampler.cpp` | — | Missing | 14b |
| 17 audio effects | `servers/audio/effects` | — | Missing | 14b |
| Audio drivers | `drivers/pulseaudio`, `drivers/alsa`, `drivers/wasapi`, `drivers/coreaudio` | — | Missing | 14b |
| Stream base, WAV, Ogg Vorbis, MP3 | `scene/resources/audio/audio_stream.cpp`, `scene/resources/audio/audio_stream_wav.cpp`, `modules/vorbis/audio_stream_ogg_vorbis.cpp`, `modules/mp3/audio_stream_mp3.cpp` | — | Missing | 14b |
| 3D attenuation | `scene/3d/audio_stream_player_3d.cpp` | — | Missing | 14b |
| Animation graph: state machine, blend tree, blend spaces | `scene/animation/animation_tree.cpp`, `scene/animation/animation_node_state_machine.cpp`, `scene/animation/animation_blend_tree.cpp` | — | Missing | 14b |
| AnimationMixer, tracks and interpolation (makima new in 4.8) | `scene/animation/animation_mixer.cpp`, `scene/resources/animation.cpp` | — | Missing | 14b |

### Foundation and importer

| Technique | Godot 4.8 file | Runic file | Status | Slice |
| :---- | :---- | :---- | :---- | :---- |
| AABB, Plane, Frustum, Rect, Rect2i, Basis, approximate comparison | `core/math/aabb.cpp`, `core/math/plane.cpp`, `core/math/projection.cpp`, `core/math/rect2.h`, `core/math/rect2.cpp`, `core/math/rect2i.h`, `core/math/basis.cpp`, `core/math/math_funcs.h` | `Engine/Foundation/Math/` (`Public/AABB.hpp`, `Plane.hpp`, `Frustum.hpp`, `Rect.hpp`, `Rect2i.hpp`, `Basis.hpp`, `Approx.hpp`, `Source/Geometry/`) | Partial (Runic::Math, on 4.8 since MATH-2): the functions the Engine uses, with 4.8's changes to them, `intersects_ray` and `from_points`; Rect2's `intersection_transformed` and `intersects_transformed` wait for `Transform2D` (the Canvas rung or UI-1); Math's ARCHITECTURE.md lists every 4.8 change and what came of it | 0, 14a |
| RID and its pools, the paged allocator, the spin lock, the hash functions the ports call | `core/templates/rid.h`, `core/templates/rid_owner.h`, `core/templates/paged_allocator.h`, `core/os/spin_lock.h`, `core/templates/hashfuncs.h` | `Engine/Foundation/Core/` (`Public/Rid.hpp`, `RidOwner.hpp`, `PagedAllocator.hpp`, `SpinLock.hpp`, `HashFunctions.hpp`) | Ported (REN-6 checkpoint 1, step 3): whole, from `hashfuncs.h` only the three functions the ports call; Godot's RID tests ported | 14b |
| Half floats, the clock direction | `core/math/math_funcs.h`, `core/math/math_defs.h` | `Engine/Foundation/Core/` (`Public/HalfFloat.hpp`, `Image.hpp`) | Ported (REN-6 checkpoint 1, step 5, part 3): `halfbits_to_floatbits`, `halfptr_to_float`, `half_to_float` and `make_half_float` exactly Godot's, which Image and the texture storage use (Core's own rounding ones are gone); `ClockDirection` for `Image::rotate_90`; the rest of both files is Math's (`Approx.hpp`) or not used | 14b |
| Image: formats, mipmaps, compression, decompression, filling, the 3D validation | `core/io/image.cpp` | `Core/Source/Image/Image.cpp`, `Core/Source/Image/ImageResize.cpp` | Partial (Runic::Core since REN-6 checkpoint 1, step 5, from the Importer; on 4.8 since IMP-3, resize included; decompression, filling and the 3D validation since REN-6): `rotate_90` since part 3; no crop, blit, flips, `rotate_180` or roughness mipmaps yet; the codec hooks are a table the caller passes; the CPU compressors stand in for the GPU one | 12, 14a, 14b |
| Image decompression: BC and BPTC (bcdec), ETC1, ETC2 and EAC (Godot's etcpak block decoders), ASTC (astc-encoder) | `modules/bcdec/image_decompress_bcdec.cpp`, `modules/etcpak/image_decompress_etcpak.cpp`, `modules/astcenc/image_compress_astcenc.cpp` | `Renderer/Source/ImageCodecs/` | Ported (REN-6 checkpoint 1, step 5): whole; the texture storage passes them to `Image::Decompress` | 14b |
| Variant, as a typed shader value | `core/variant/variant.h`, `core/variant/variant.cpp`, `core/variant/variant_op.cpp`, `core/math/transform_2d.h`, `core/math/transform_3d.h`, `core/math/projection.cpp` | `Renderer/Public/ShaderValue.hpp`, `Renderer/Source/Shaders/ShaderValue.cpp` | Partial (REN-6 checkpoint 1, step 5, part 5): Godot's whole type list, with the constructors, conversions and comparison the material storage and the shading language read; a string, object, dictionary, AABB, callable, signal or node path is never held (a texture uniform holds its RID) | 14b |
| Property info | `core/object/property_info.h` | `Renderer/Source/Shaders/PropertyInfo.hpp` | Partial (REN-6 checkpoint 1, step 5, part 5): the property, its hints and usage flags; Godot's Dictionary and GDExtension conversions are not taken | 14b |
| The self list | `core/templates/self_list.h` | `Renderer/Source/Storage/SelfList.hpp` | Ported (REN-6 checkpoint 1, step 5, part 5): whole; the material storage queues its updates on it | 14b |
| Vector4i | `core/math/vector4i.h` | `Engine/Foundation/Math/` (`Public/Math.hpp`, `IVec4`) | Partial (REN-6 checkpoint 1, step 5, part 5): the type, as GLM's `ivec4`, for the shader values | 14b |
| Mesh LODs and shadow meshes at import | `scene/resources/3d/importer_mesh.cpp` | `Engine/Tools/Importer/` (`Public/ImporterMesh.hpp`, `Source/Gltf/ImporterMesh.cpp`) | Partial (Runic::Importer, IMP-4): `generate_lods`, `create_shadow_mesh` and `optimize_indices` whole, bit for bit with Godot 4.8's import (references in the Importer's `Tests/References`); missing: the single-mesh merge (`merge_importer_meshes`, with a single-mesh import), convex decomposition (V-HACD, with a decomposition preset), the navigation mesh (with COOK-6) and the lightmap unwrap (with the lightmapper); Godot's shape builders are replaced by the Importer's collision meshes and the Cooker; the renderer's choice among the levels is the row "Mesh LOD by screen size" | 14b |

### Next to the ported modules

Parts of Godot that sit beside the modules above and that no plan names yet. The owner decides each before slice 14b: in, later or excluded.

| Part | Godot 4.8 file | Why it matters |
| :---- | :---- | :---- |
| Skeleton modifiers: IK, look-at, spring bones, retargeting | `scene/3d/skeleton_modifier_3d.cpp` and the modifiers beside it | Feet on slopes, heads that follow a target, cloaks and hair that swing |
| Interactive, playlist and synchronized music streams | `modules/interactive_music/audio_stream_interactive.cpp` | Overlaps MusicDirector (AUD-2) |
| Randomizer and generator streams | `scene/resources/audio/audio_stream_generator.cpp` | Varied footsteps and hits; sound made in code |
| Theora video | `modules/theora/video_stream_theora.cpp` | Prerecorded video, if the game ever plays any |

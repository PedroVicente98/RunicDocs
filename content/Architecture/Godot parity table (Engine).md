---
title: "Godot parity table (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-26"
modified: "2026-12-28"
---

What the Engine has of each Godot technique, one row each. The rule is in [[Godot-derived code (Engine)#One to one|One to one]]: a module is ported whole, and a row may stay missing only if the owner excluded it, with a reason. The table started on 26 December 2026 from RunicEngine's branch stage-a-part-2 (commit 225572a) and Godot 4.8-stable (6b1d992). The package that ports a technique updates its row in the same change; a technique found in a ported Godot file that has no row gets one.

**Status:** Ported (Godot's implementation, whole), Partial (what is missing is named), Missing, Later (planned, not now), Excluded (by the owner). "From 4.7.2" means slice 14a still brings its 4.8 changes. The Runic files of the first table are under `Engine/Presentation/Renderer/Source/`.

### 3D renderer

| Technique | Godot 4.8 file | Runic file | Status | Slice |
| :---- | :---- | :---- | :---- | :---- |
| Rendering device: buffers, textures, pipelines, draw and compute lists, frames in flight | `servers/rendering/rendering_device.cpp` | `Device/RenderDevice.cpp` | Partial (on 4.8 since REN-14, with the texture-type check of uniform sets; on Godot's driver interface since REN-6 checkpoint 1, step 2: Godot's GPU choice, main and present queues, shaders through the driver's shader container, the pipeline cache's size and save, the flush at the end): no texture slices, transfer workers, GPU-mappable buffers or linear uniform-set pools; the device is ported whole in step 3 | 2, 14b |
| Device formats, enums and states (every data format, its sizes and blocks, the stages, uniform types, primitives, stencil, logic and blend operations, limits, features) | `servers/rendering/rendering_device_commons.cpp` | `Device/DeviceCommons.cpp`, `Public/RenderDeviceTypes.hpp` | Partial (REN-6 checkpoint 1, step 1): the file is ported whole; the device takes the pipeline states and makes the texel-buffer, input-attachment, dynamic and acceleration-structure uniforms in steps 2 and 3, and the reflection fills the rest of ShaderUniform and ShaderReflection with rendering_shader_container (step 3) | 14b |
| Render graph | `servers/rendering/rendering_device_graph.cpp` | `Device/RenderGraph.cpp` | Partial (on Godot's driver interface since REN-6 checkpoint 1, step 2, with its subresource ranges): no secondary command buffers, discardable attachments or timestamps; ported whole in step 3 | 2, 14b |
| Vulkan driver, whole: the device and its extensions, memory, buffers (dynamic and persistent too), textures and shared slices, samplers (immutable too), vertex formats, barriers, fences, semaphores, queues and pools, swap chains, shaders, uniform sets and linear pools, transfers, render passes and subpasses, pipelines and their cache and statistics, compute, timestamps, labels, breadcrumbs and the device fault report | `drivers/vulkan/rendering_device_driver_vulkan.cpp`, `drivers/vulkan/rendering_context_driver_vulkan.cpp`, `drivers/vulkan/vulkan_hooks.cpp`, `drivers/vulkan/godot_vulkan.h` | `Drivers/Vulkan/VulkanDriver.cpp`, `Drivers/Vulkan/VulkanContext.cpp`, `Drivers/Vulkan/VulkanHooks.cpp` | Ported (REN-6 checkpoint 1, step 2). Godot's two patches to VMA (lazily allocated bytes, the AMD integrated-GPU allocation count) are reproduced through VMA's public interface; Android's Swappy and pre-rotation stay Godot's no-ops off Android; a device without a window asks for no surface extensions | 2, 14b |
| Ray tracing on the device (acceleration structures, pipelines) | `servers/rendering/rendering_device.cpp`, `drivers/vulkan/rendering_device_driver_vulkan.cpp` | `Drivers/Vulkan/VulkanDriver.cpp` | Partial (REN-6 checkpoint 1, step 2): the driver's acceleration structures (BLAS, TLAS, builds, scratch sizes), ray tracing pipelines, shader binding tables and trace rays are ported; the device's API comes with step 3 | 14b |
| Driver interface and context: every driver method, its structures and trait defaults; devices, surfaces, the driver's creation | `servers/rendering/rendering_device_driver.cpp`, `servers/rendering/rendering_context_driver.cpp` | `Device/DeviceDriver.cpp`, `Device/ContextDriver.cpp` | Ported (REN-6 checkpoint 1, step 2) | 14b |
| Shader container: a shader's reflection and SPIR-V in Godot's container, to and from bytes, compressed with smol-v and zstd, specialized by re-spirv | `servers/rendering/rendering_shader_container.cpp`, `drivers/vulkan/rendering_shader_container_vulkan.cpp` | `Device/ShaderContainer.cpp`, `Drivers/Vulkan/VulkanShaderContainer.cpp` | Ported (REN-6 checkpoint 1, step 2); the device still keeps slice 2's reflection (`Shaders/ShaderReflection.cpp`) for its own layout until step 3 | 2, 14b |
| Shader language, preprocessor, compiler | `servers/rendering/shader_language.cpp`, `servers/rendering/shader_preprocessor.cpp`, `servers/rendering/shader_compiler.cpp` | `Shaders/ShaderLanguage.cpp`, `Shaders/ShaderPreprocessor.cpp`, `Shaders/ShaderCompiler.cpp` | Partial (on 4.8 since REN-14): no global shader uniforms, no code completion | 3, 14b |
| Shader variants and their cache on disk | `servers/rendering/renderer_rd/shader_rd.cpp` | `Shaders/ShaderTemplate.cpp` | Partial: no disk cache or groups | 3, 14b |
| Ubershaders and background pipeline compiles | `servers/rendering/renderer_rd/pipeline_hash_map_rd.h`, `servers/rendering/renderer_rd/forward_clustered/scene_shader_forward_clustered.cpp` | — | Missing | 14b |
| Global and per-instance shader uniforms | `servers/rendering/renderer_rd/storage_rd/material_storage.cpp`, `servers/rendering/instance_uniforms.cpp` | — | Missing | 14b |
| Material storage, next pass, alpha scissor | `servers/rendering/renderer_rd/storage_rd/material_storage.cpp` | `Storage/MaterialStorage.cpp` | Partial: no next pass or alpha-scissor path | 4, 14b |
| Standard material generator | `scene/resources/material.cpp` | `Scene/DebugLayerRenderer.cpp` | Partial: only the gizmo and label materials | 5, 14b |
| Texture storage and render targets | `servers/rendering/renderer_rd/storage_rd/texture_storage.cpp` | `Storage/TextureStorage.cpp` | Partial: RGBA8 2D images only | 4, 14b |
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
| AABB, Plane, Frustum, Rect, Basis, approximate comparison | `core/math/aabb.cpp`, `core/math/plane.cpp`, `core/math/projection.cpp`, `core/math/rect2.h`, `core/math/rect2.cpp`, `core/math/basis.cpp`, `core/math/math_funcs.h` | `Engine/Foundation/Math/` (`Public/AABB.hpp`, `Plane.hpp`, `Frustum.hpp`, `Rect.hpp`, `Basis.hpp`, `Approx.hpp`, `Source/Geometry/`) | Partial (Runic::Math, on 4.8 since MATH-2): the functions the Engine uses, with 4.8's changes to them, `intersects_ray` and `from_points`; Rect2's `intersection_transformed` and `intersects_transformed` wait for `Transform2D` (the Canvas rung or UI-1); Math's ARCHITECTURE.md lists every 4.8 change and what came of it | 0, 14a |
| Image: formats, mipmaps, compression | `core/io/image.cpp` | — | Partial (Runic::Importer), on 4.8 since IMP-3, resize included: no crop, blit, rotate, roughness mipmaps or decompression yet; the CPU compressors stand in for the GPU one | 12, 14a |
| Mesh LODs and shadow meshes at import | `scene/resources/3d/importer_mesh.cpp` | `Engine/Tools/Importer/` (`Public/ImporterMesh.hpp`, `Source/Gltf/ImporterMesh.cpp`) | Partial (Runic::Importer, IMP-4): `generate_lods`, `create_shadow_mesh` and `optimize_indices` whole, bit for bit with Godot 4.8's import (references in the Importer's `Tests/References`); missing: the single-mesh merge (`merge_importer_meshes`, with a single-mesh import), convex decomposition (V-HACD, with a decomposition preset), the navigation mesh (with COOK-6) and the lightmap unwrap (with the lightmapper); Godot's shape builders are replaced by the Importer's collision meshes and the Cooker; the renderer's choice among the levels is the row "Mesh LOD by screen size" | 14b |

### Next to the ported modules

Parts of Godot that sit beside the modules above and that no plan names yet. The owner decides each before slice 14b: in, later or excluded.

| Part | Godot 4.8 file | Why it matters |
| :---- | :---- | :---- |
| Skeleton modifiers: IK, look-at, spring bones, retargeting | `scene/3d/skeleton_modifier_3d.cpp` and the modifiers beside it | Feet on slopes, heads that follow a target, cloaks and hair that swing |
| Interactive, playlist and synchronized music streams | `modules/interactive_music/audio_stream_interactive.cpp` | Overlaps MusicDirector (AUD-2) |
| Randomizer and generator streams | `scene/resources/audio/audio_stream_generator.cpp` | Varied footsteps and hits; sound made in code |
| Theora video | `modules/theora/video_stream_theora.cpp` | Prerecorded video, if the game ever plays any |

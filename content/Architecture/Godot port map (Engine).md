---
title: "Godot port map (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-26"
modified: "2026-12-30"
---

Every Godot file of the ported modules, where it goes and which package brings it, so nothing is skipped in silence. The [[Godot parity table (Engine)]] says which techniques the Engine has; this map says which files they come from. The rules are in [[Godot-derived code (Engine)#One to one|One to one]] and the run that follows this map is in [[Continuous development (Engine)]].

Made on 26 December 2026 from Godot 4.8-stable (6b1d992), its diff against 4.7.2-stable (ed1daf0b) and the origin lines of RunicEngine's branch stage-a-part-2 (225572a).

* **Lines** count the .cpp and .h (or .glsl) together in 4.8, comments included. **4.8 diff** is what changed since 4.7.2.
* **Runic today** is the file that already derives from it; it does not mean the file is complete. **Goes to** is the folder; the package's contract sets the file names.
* **A package closes only when each of its files is read whole** and every function in it is ported, named in the parity table, or left out with a reason in the module's ARCHITECTURE.md.
* A Godot file found on the way that has no row here gets one.

### Slice 14a: files Phase A derived from

Port the diff of each file, where Runic took the code it touches. Files with no change only get the new origin line.

| Godot file | 4.8 diff | Runic file | Package |
| :---- | ----: | :---- | :---- |
| `core/io/image.cpp` | +406 −171 | `Core/Source/Image/Image.cpp`, `Core/Source/Image/ImageResize.cpp` (from IMP-3: `resize`; in the Importer until REN-6 moved it to Core, which added `decompress`, `fill`, `convert_ra_rgba8_to_rg`, `rotate_90`, the 3D validation and the static mipmap offsets) | IMP-3, REN-6 |
| `core/io/image.h` | +45 −16 | `Core/Public/Image.hpp` (in the Importer until REN-6) | IMP-3, REN-6 |
| `core/math/aabb.cpp` | +1 −1 | `Math/Source/Geometry/AABB.cpp` | MATH-2 |
| `core/math/aabb.h` | +6 −2 | `Math/Public/AABB.hpp` | MATH-2 |
| `core/math/basis.cpp` | +4 −4 | `Math/Source/Geometry/Basis.cpp` | MATH-2 |
| `core/math/basis.h` | +1 −1 | `Math/Public/Basis.hpp` | MATH-2 |
| `core/math/math_funcs.h` | +96 −74 | `Math/Public/Approx.hpp` (from MATH-2; was `Math/Source/Geometry/MathFunctions.cpp`), `Core/Public/HalfFloat.hpp` (the half floats, from REN-6) | MATH-2, REN-6 |
| `core/math/projection.cpp` | +113 −1 | `Math/Public/Frustum.hpp`, `Math/Source/Geometry/Frustum.cpp`, `Renderer/Source/Scene/SceneMath.hpp` | REN-14 |
| `core/math/rect2.h` | +28 −0 | `Math/Public/Rect.hpp`, `Math/Source/Geometry/Rect.cpp` | MATH-2 |
| `core/math/rect2.cpp` | +152 −0 | `Math/Source/Geometry/Rect.cpp` (from MATH-2: `intersects_ray`) | MATH-2 |
| `core/string/ustring.cpp` | +112 −97 | `Renderer/Source/Shaders/ShaderStrings.cpp` | REN-14 |
| `core/string/ustring.h` | +50 −35 | `Renderer/Source/Shaders/ShaderStrings.hpp` | REN-14 |
| `drivers/png/png_driver_common.cpp` | +4 −1 | `Importer/Source/Images/ImageLoaders.cpp` | IMP-3 |
| `drivers/vulkan/rendering_context_driver_vulkan.cpp` | +3 −0 | `Renderer/Source/Drivers/Vulkan/VulkanContext.cpp` | REN-14 |
| `drivers/vulkan/rendering_device_driver_vulkan.cpp` | +118 −21 | `Renderer/Source/Drivers/Vulkan/VulkanDriver.cpp` | REN-14 |
| `drivers/vulkan/rendering_device_driver_vulkan.h` | +4 −1 | `Renderer/Source/Drivers/Vulkan/VulkanDriver.hpp` | REN-14 |
| `editor/import/3d/resource_importer_scene.cpp` | +146 −80 | `Importer/Source/Gltf/GltfImport.cpp` | IMP-3 |
| `editor/import/resource_importer_texture.cpp` | +63 −34 | `Importer/Source/Cache/Importer.cpp` (its steps, no code copied) | IMP-3 |
| `modules/astcenc/image_compress_astcenc.cpp` | +53 −29 | `Importer/Source/Images/ImageCompress.cpp` (the compressor), `Renderer/Source/ImageCodecs/ImageDecompressAstcenc.cpp` (`_decompress_astc`, from REN-6) | IMP-3, REN-6 |
| `modules/cvtt/image_compress_cvtt.cpp` | +6 −7 | `Importer/Source/Images/ImageCompress.cpp` | IMP-3 |
| `modules/etcpak/image_compress_etcpak.cpp` | +10 −14 | `Importer/Source/Images/ImageCompress.cpp` | IMP-3 |
| `modules/jpg/image_loader_libjpeg_turbo.cpp` | +6 −0 | `Importer/Source/Images/ImageLoaders.cpp` | IMP-3 |
| `scene/resources/material.cpp` | +81 −24 | `Renderer/Source/Scene/Material.cpp`, `Renderer/Source/Scene/Material.hpp` (`DebugLayerRenderer`'s until REN-6 checkpoint 1, step 6, part 6) | REN-14 |
| `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered.cpp` | +230 −80 | `Renderer/Source/Scene/RenderForwardClustered.cpp` | REN-14 |
| `servers/rendering/renderer_rd/forward_clustered/scene_shader_forward_clustered.cpp` | +39 −3 | `Renderer/Source/Scene/SceneShaderForwardClustered.cpp`, `Renderer/Source/Scene/SceneShaderForwardClustered.hpp` | REN-14 |
| `servers/rendering/renderer_rd/renderer_compositor_rd.cpp` | +13 −7 | `Renderer/Source/Scene/RendererCompositorRd.cpp`, `Renderer/Source/Scene/RendererCompositorRd.hpp` (`ScreenBlit`'s until REN-6 checkpoint 1, step 6, part 5) | REN-14 |
| `servers/rendering/renderer_rd/shader_rd.cpp` | +37 −21 | `Renderer/Source/Shaders/ShaderTemplate.cpp` | REN-14 |
| `servers/rendering/renderer_rd/shaders/area_lights_inc.glsl` | +3 −3 | `Renderer/Source/Shaders/Scene/area_lights_inc.glsl` | REN-14 |
| `servers/rendering/renderer_rd/shaders/forward_clustered/integrate_dfg.glsl` | +6 −46 | `Renderer/Source/Shaders/BuiltIn/integrate_dfg.glsl` | REN-14 |
| `servers/rendering/renderer_rd/shaders/forward_clustered/scene_forward_clustered.glsl` | +180 −87 | `Renderer/Source/Shaders/Scene/forward_clustered/scene_forward_clustered.glsl` | REN-14 |
| `servers/rendering/renderer_rd/shaders/forward_clustered/scene_forward_clustered_inc.glsl` | +28 −8 | `Renderer/Source/Shaders/Scene/forward_clustered/scene_forward_clustered_inc.glsl` | REN-14 |
| `servers/rendering/renderer_rd/shaders/light_data_inc.glsl` | +2 −1 | `Renderer/Source/Shaders/Scene/light_data_inc.glsl` | REN-14 |
| `servers/rendering/renderer_rd/shaders/scene_data_inc.glsl` | +10 −6 | `Renderer/Source/Shaders/Scene/scene_data_inc.glsl` | REN-14 |
| `servers/rendering/renderer_rd/shaders/scene_forward_gi_inc.glsl` | +2 −2 | `Renderer/Source/Shaders/Scene/scene_forward_gi_inc.glsl` | REN-14 |
| `servers/rendering/renderer_rd/shaders/scene_forward_lights_inc.glsl` | +11 −13 | `Renderer/Source/Shaders/Scene/scene_forward_lights_inc.glsl` | REN-14 |
| `servers/rendering/renderer_rd/storage_rd/light_storage.cpp` | +42 −8 | `Renderer/Source/Scene/RenderForwardClustered.cpp`, `Renderer/Source/Scene/SceneCull.cpp` | REN-14 |
| `servers/rendering/renderer_rd/storage_rd/material_storage.cpp` | +45 −5 | `Renderer/Source/Storage/MaterialStorage.cpp`, `Renderer/Source/Storage/MaterialStorage.hpp` (whole from REN-6) | REN-14, REN-6 |
| `servers/rendering/renderer_rd/storage_rd/material_storage.h` | +5 −0 | `Renderer/Source/Scene/SceneMath.hpp`, `Renderer/Source/Storage/MaterialStorage.hpp` (whole from REN-6) | REN-14, REN-6 |
| `servers/rendering/renderer_rd/storage_rd/mesh_storage.cpp` | +74 −26 | `Renderer/Source/Storage/MeshStorage.cpp`, `Renderer/Source/Storage/MeshStorage.hpp` (whole from REN-6) | REN-14, REN-6 |
| `servers/rendering/renderer_rd/storage_rd/render_scene_data_rd.cpp` | +11 −0 | `Renderer/Source/Scene/RenderForwardClustered.cpp` (`update_ubo`'s fill until REN-6 step 6), `Renderer/Source/Storage/RenderSceneDataRd.cpp` (the rest, from REN-6) | REN-14, REN-6 |
| `servers/rendering/renderer_rd/storage_rd/texture_storage.cpp` | +287 −72 | `Renderer/Source/Storage/TextureStorage.cpp`, `Renderer/Source/Storage/TextureStorage.hpp` | REN-14 |
| `servers/rendering/renderer_scene_cull.cpp` | +115 −89 | `Renderer/Source/Scene/SceneCull.cpp`, `Renderer/Source/Scene/SceneCull.hpp` | REN-14 |
| `servers/rendering/rendering_device.cpp` | +414 −132 | `Renderer/Source/Device/RenderDevice.cpp` | REN-14 |
| `servers/rendering/rendering_device.h` | +29 −5 | `Renderer/Source/Device/DeviceResources.hpp` | REN-14 |
| `servers/rendering/rendering_device_driver.h` | +15 −2 | `Renderer/Source/Device/DeviceDriver.hpp` | REN-14 |
| `servers/rendering/rendering_device_graph.cpp` | +59 −8 | `Renderer/Source/Device/RenderGraph.cpp` | REN-14 |
| `servers/rendering/rendering_device_graph.h` | +9 −1 | `Renderer/Source/Device/RenderGraph.hpp` | REN-14 |
| `servers/rendering/rendering_server.cpp` | +26 −3 | `Renderer/Source/Storage/SurfaceArrays.cpp` (the surface packing, whole from REN-6; it was in `MeshStorage.cpp`), `Renderer/Source/Storage/MaterialStorage.cpp` (`global_shader_uniform_type_get_shader_datatype`, from REN-6) | REN-14, REN-6 |
| `servers/rendering/rendering_shader_container.cpp` | +51 −18 | `Renderer/Source/Shaders/ShaderReflection.cpp` | REN-14 |
| `servers/rendering/shader_compiler.cpp` | +52 −25 | `Renderer/Source/Shaders/ShaderCompiler.cpp` | REN-14 |
| `servers/rendering/shader_compiler.h` | +3 −0 | `Renderer/Source/Shaders/ShaderCompiler.hpp` | REN-14 |
| `servers/rendering/shader_language.cpp` | +286 −193 | `Renderer/Source/Shaders/ShaderLanguage.cpp` | REN-14 |
| `servers/rendering/shader_language.h` | +26 −8 | `Renderer/Source/Shaders/ShaderLanguage.hpp` | REN-14 |
| `servers/rendering/shader_preprocessor.cpp` | +48 −38 | `Renderer/Source/Shaders/ShaderPreprocessor.cpp` | REN-14 |
| `servers/rendering/shader_types.cpp` | +19 −16 | `Renderer/Source/Shaders/ShaderTypes.cpp` | REN-14 |

**50 files changed** (+3,405 −1,469); 19 did not: `plane.cpp`, `plane.h`, `vector3.cpp`, `rendering_context_driver_vulkan.h`, `register_types.cpp`, `tone_mapper.cpp`, `blit.glsl`, `cluster_data_inc.glsl`, `decal_data_inc.glsl`, `tonemap.glsl`, `half_inc.glsl`, `oct_inc.glsl`, `scene_forward_aa_inc.glsl`, `scene_forward_vertex_lights_inc.glsl`, `shader_expression.cpp`, `shader_expression.h`, `shader_types.h`, `shader_warnings.cpp`, `shader_warnings.h`.

**New in 4.8 with no Phase A file** (screen-space contact shadows, multi-bounce AO, texture streaming, trails, bicubic filtering) comes in slice 14b with its checkpoint, not in 14a. A diff that touches a ported file only to call one of them waits for that checkpoint.

### Slice 14b: whole modules

| Part | Files or pairs | Lines in 4.8 |
| :---- | ----: | ----: |
| REN-6 · checkpoint 1 · Device, shaders and storage | 67 | 96,921 |
| REN-6 · checkpoint 2 · Scene culling | 6 | 10,041 |
| REN-6 · checkpoint 3 · Clusters, lights and shadows | 13 | 7,931 |
| REN-6 · checkpoint 4 · Sky, fog and GI | 26 | 18,470 |
| REN-6 · checkpoint 5 · Effects, antialiasing and upscaling | 61 | 16,603 |
| REN-6 · checkpoint 6 · Decals, particles, skeletons, trails, streaming | 13 | 11,001 |
| REN-6 · checkpoint 7 · Ubershaders and pipeline compiles | 2 | 373 |
| REN-7 · 2D canvas | 7 | 9,466 |
| TXT-1 · Text | 10 | 16,279 |
| AUD-3 · Server and streams | 20 | 10,931 |
| AUD-3 · Effects | 19 | 5,855 |
| AUD-3 · Drivers | 4 | 3,553 |
| ANIM-1 · Animation | 9 | 19,929 |
| IMP-4 · Mesh LODs at import | 1 | 1,725 |
| **Total** | **258** | **229,078** |

The lines are what has to be read, not what has to be written: Godot's API, bindings and comments shrink on the way, and slices 2 to 5 already ported part of checkpoint 1.

#### REN-6 · checkpoint 1 · Device, shaders and storage

Goes to `Renderer/Source/Device`, `Renderer/Source/Drivers/Vulkan`, `Renderer/Source/Storage`, `Renderer/Source/Scene`, `Renderer/Source/Shaders`, `Renderer/Source/ImageCodecs`. Large files are shared: `render_forward_clustered`, `mesh_storage`, `texture_storage`, `material_storage` and `renderer_scene_render_rd` start here, and each later checkpoint adds the parts it needs. `area_lights` and probes live in `light_storage` (checkpoint 3); decals in `texture_storage` (checkpoint 6).

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `drivers/vulkan/godot_vulkan` | 44 | — | `Renderer/Source/Drivers/Vulkan/VulkanContext.hpp` |
| `drivers/vulkan/rendering_context_driver_vulkan` | 1,323 | +3 −0 | `Renderer/Source/Drivers/Vulkan/VulkanContext.cpp`, `Renderer/Source/Drivers/Vulkan/VulkanContext.hpp` |
| `drivers/vulkan/rendering_device_driver_vulkan` | 8,441 | +122 −22 | `Renderer/Source/Drivers/Vulkan/VulkanDriver.cpp`, `Renderer/Source/Drivers/Vulkan/VulkanDriver.hpp` |
| `drivers/vulkan/rendering_shader_container_vulkan` | 189 | +7 −3 | `Renderer/Source/Drivers/Vulkan/VulkanShaderContainer.cpp`, `Renderer/Source/Drivers/Vulkan/VulkanShaderContainer.hpp` |
| `drivers/vulkan/vulkan_hooks` | 98 | — | `Renderer/Source/Drivers/Vulkan/VulkanHooks.cpp`, `Renderer/Source/Drivers/Vulkan/VulkanHooks.hpp` |
| `modules/bcdec/image_decompress_bcdec` | 349 | +1 −1 | `Renderer/Source/ImageCodecs/ImageDecompressBcdec.cpp`, `Renderer/Source/ImageCodecs/ImageDecompressors.hpp` |
| `modules/etcpak/image_decompress_etcpak` | 287 | +1 −1 | `Renderer/Source/ImageCodecs/ImageDecompressEtcpak.cpp`, `Renderer/Source/ImageCodecs/ImageDecompressors.hpp` |
| `scene/resources/material` | 5,100 | +82 −24 | `Renderer/Source/Scene/Material.cpp`, `Renderer/Source/Scene/Material.hpp` (since step 6, part 6: whole but for `_mark_initialized` (REN-7), texture streaming (checkpoint 6) and the editor's calls (slice 18), named in place) |
| `scene/resources/shader` | 415 | +4 −6 | `Renderer/Source/Scene/Shader.cpp`, `Renderer/Source/Scene/Shader.hpp` (since step 6, part 6, found on the way: ShaderMaterial draws with it; whole but for the editor's calls, slice 18) |
| `scene/resources/shader_include` | 138 | +1 −1 | Not a class (D141): the include loader the caller gives (`Renderer/Source/Shaders/ShaderCommon.hpp`) stands for it, and the Shader resource keeps the paths its code includes and compiles again when one changes (`Renderer/Source/Scene/Shader.cpp`, since step 6, part 6) |
| `servers/rendering/instance_uniforms` | 256 | — | `Renderer/Source/Storage/InstanceUniforms.cpp`, `Renderer/Source/Storage/InstanceUniforms.hpp` |
| `servers/rendering/multi_uma_buffer` | 417 | — | `Renderer/Source/Device/MultiUmaBuffer.hpp` |
| `servers/rendering/renderer_compositor` | 165 | — | `Renderer/Source/Scene/RendererCompositor.cpp`, `Renderer/Source/Scene/RendererCompositor.hpp` (since step 6, part 5) |
| `servers/rendering/renderer_rd/forward_clustered/render_forward_clustered` | 6,338 | +255 −85 | `Renderer/Source/Scene/RenderForwardClustered.cpp`, `Renderer/Source/Scene/RenderForwardClustered.hpp` (the geometry instances, the pipelines compiled ahead, the render lists and the shadow passes from step 6, part 3; the frame, the render buffers' data, the lookup textures, the base set and the material, UV2, SDFGI and heightfield passes from part 4; what a later checkpoint's module does is named in place) |
| `servers/rendering/renderer_rd/forward_clustered/scene_shader_forward_clustered` | 1,481 | +45 −3 | `Renderer/Source/Scene/SceneShaderForwardClustered.cpp`, `Renderer/Source/Scene/SceneShaderForwardClustered.hpp` |
| `servers/rendering/renderer_rd/framebuffer_cache_rd` | 386 | — | `Renderer/Source/Storage/FramebufferCacheRd.cpp`, `Renderer/Source/Storage/FramebufferCacheRd.hpp` |
| `servers/rendering/renderer_rd/pipeline_cache_rd` | 220 | — | `Renderer/Source/Storage/PipelineCacheRd.cpp`, `Renderer/Source/Storage/PipelineCacheRd.hpp` |
| `servers/rendering/renderer_rd/renderer_compositor_rd` | 573 | +13 −7 | `Renderer/Source/Scene/RendererCompositorRd.cpp`, `Renderer/Source/Scene/RendererCompositorRd.hpp` (since step 6, part 5: whole but for the canvas, light storage, particles and fog it makes, which come with their modules; GL's `create`, `make_current` and `is_viable` excluded) |
| `servers/rendering/renderer_rd/renderer_scene_render_rd` | 2,294 | +28 −42 | `Renderer/Source/Scene/RendererSceneRenderRd.cpp`, `Renderer/Source/Scene/RendererSceneRenderRd.hpp` (since step 6, part 4: whole but for what a later checkpoint's module does, named in place) |
| `servers/rendering/renderer_rd/shader_rd` | 1,545 | +41 −21 | `Renderer/Source/Shaders/ShaderRd.cpp`, `Renderer/Source/Shaders/ShaderRd.hpp`, `Renderer/Source/Shaders/ShaderTemplate.cpp`, `Renderer/Source/Shaders/ShaderTemplate.hpp` |
| `servers/rendering/renderer_rd/shaders/blit.glsl` | 191 | — | `Renderer/Source/Shaders/BuiltIn/blit.glsl` |
| `servers/rendering/renderer_rd/shaders/forward_clustered/best_fit_normal.glsl` | 43 | — | `Renderer/Source/Shaders/BuiltIn/best_fit_normal.glsl` (since step 6, part 4) |
| `servers/rendering/renderer_rd/shaders/forward_clustered/integrate_dfg.glsl` | 116 | +6 −46 | `Renderer/Source/Shaders/BuiltIn/integrate_dfg.glsl` |
| `servers/rendering/renderer_rd/shaders/forward_clustered/scene_forward_clustered.glsl` | 3,226 | +180 −87 | `Renderer/Source/Shaders/Scene/forward_clustered/scene_forward_clustered.glsl` |
| `servers/rendering/renderer_rd/shaders/forward_clustered/scene_forward_clustered_inc.glsl` | 533 | +28 −8 | `Renderer/Source/Shaders/Scene/forward_clustered/scene_forward_clustered_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/half_inc.glsl` | 43 | — | `Renderer/Source/Shaders/Scene/half_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/oct_inc.glsl` | 51 | — | `Renderer/Source/Shaders/Scene/oct_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/samplers_inc.glsl` | 12 | — | `Renderer/Source/Shaders/Scene/samplers_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/scene_data_inc.glsl` | 88 | +10 −6 | `Renderer/Source/Shaders/Scene/scene_data_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/tex_blit.glsl` | 131 | +5 −2 | `Renderer/Source/Shaders/Scene/tex_blit.glsl` (the texture blit, with the material storage in step 5, part 5) |
| `servers/rendering/renderer_rd/storage_rd/forward_id_storage` | 66 | — | `Renderer/Source/Storage/ForwardIdStorage.hpp` |
| `servers/rendering/renderer_rd/storage_rd/material_storage` | 3,337 | +50 −5 | `Renderer/Source/Storage/MaterialStorage.cpp`, `Renderer/Source/Storage/MaterialStorage.hpp` (whole from step 5, part 5), `Renderer/Source/Scene/SceneMath.hpp` (the `store_*` helpers) |
| `servers/rendering/renderer_rd/storage_rd/mesh_storage` | 3,391 | +80 −26 | `Renderer/Source/Storage/MeshStorage.cpp`, `Renderer/Source/Storage/MeshStorage.hpp` (whole from step 5, part 6, but for the skeletons and mesh instances: checkpoint 6) |
| `servers/rendering/renderer_rd/storage_rd/render_buffer_custom_data_rd` | 45 | — | `Renderer/Source/Storage/RenderBufferCustomDataRd.hpp` |
| `servers/rendering/renderer_rd/storage_rd/render_data_rd` | 101 | +1 −0 | `Renderer/Source/Storage/RenderDataRd.hpp` (since step 6, part 2) |
| `servers/rendering/renderer_rd/storage_rd/render_scene_buffers_rd` | 1,374 | +54 −12 | `Renderer/Source/Storage/RenderSceneBuffersRd.cpp`, `Renderer/Source/Storage/RenderSceneBuffersRd.hpp` (the MSAA helpers from step 5, part 4; whole from part 7, but for the VRS texture: checkpoint 5) |
| `servers/rendering/renderer_rd/storage_rd/render_scene_data_rd` | 507 | +21 −6 | `Renderer/Source/Storage/RenderSceneDataRd.cpp`, `Renderer/Source/Storage/RenderSceneDataRd.hpp` (from step 5, part 7; `update_ubo` since step 6, part 4) |
| `servers/rendering/renderer_rd/storage_rd/texture_storage` | 6,464 | +299 −73 | `Renderer/Source/Storage/TextureStorage.cpp`, `Renderer/Source/Storage/TextureStorage.hpp` (the textures from step 5, part 3; the render targets from part 4; the texture blit and the canvas texture info from part 5) |
| `servers/rendering/renderer_rd/storage_rd/utilities` | 471 | +3 −0 | `Renderer/Source/Storage/Utilities.cpp`, `Renderer/Source/Storage/Utilities.hpp` |
| `servers/rendering/renderer_rd/uniform_set_cache_rd` | 357 | +59 −0 | `Renderer/Source/Storage/UniformSetCacheRd.cpp`, `Renderer/Source/Storage/UniformSetCacheRd.hpp` |
| `servers/rendering/renderer_scene_render` | 973 | +8 −129 | `Renderer/Source/Scene/RendererSceneRender.cpp`, `Renderer/Source/Scene/RendererSceneRender.hpp` (since step 6, part 2; `set_multiview_camera` is XR's, excluded) |
| `servers/rendering/renderer_viewport` | 2,100 | +39 −11 | `Renderer/Source/Scene/RendererViewport.cpp`, `Renderer/Source/Scene/RendererViewport.hpp` (since step 6, part 5: whole but for the canvases (REN-7) and the shadow atlas (checkpoint 3), named in place; the occlusion culling's buffers since checkpoint 2, step 2; XR excluded) |
| `servers/rendering/rendering_context_driver` | 382 | — | `Renderer/Source/Device/ContextDriver.cpp`, `Renderer/Source/Device/ContextDriver.hpp` |
| `servers/rendering/rendering_device` | 12,650 | +443 −137 | `Renderer/Public/RenderDevice.hpp`, `Renderer/Source/Device/RenderDevice.cpp`, `Renderer/Source/Device/RenderingDevice.cpp`, `Renderer/Source/Device/RenderingDevice.hpp` |
| `servers/rendering/rendering_device_commons` | 2,177 | +43 −16 | `Renderer/Public/RenderDeviceTypes.hpp`, `Renderer/Source/Device/DeviceCommons.cpp` |
| `servers/rendering/rendering_device_driver` | 1,048 | +26 −3 | `Renderer/Source/Device/DeviceDriver.cpp`, `Renderer/Source/Device/DeviceDriver.hpp` |
| `servers/rendering/rendering_device_enums` | 46 | — | `Renderer/Public/RenderDevice.hpp` (DeviceKind) |
| `servers/rendering/rendering_device_graph` | 3,853 | +68 −9 | `Renderer/Source/Device/RenderGraph.cpp`, `Renderer/Source/Device/RenderGraph.hpp` |
| `servers/rendering/rendering_server_enums` | 959 | +15 −1 | `Renderer/Public/RenderingServerEnums.hpp` |
| `servers/rendering/rendering_shader_container` | 1,361 | +59 −26 | `Renderer/Source/Device/ShaderContainer.cpp`, `Renderer/Source/Device/ShaderContainer.hpp` |
| `servers/rendering/rendering_shader_library` | 54 | — | `Renderer/Source/Device/RenderingShaderLibrary.hpp` |
| `servers/rendering/shader_compiler` | 1,858 | +55 −25 | `Renderer/Source/Shaders/ShaderCompiler.cpp`, `Renderer/Source/Shaders/ShaderCompiler.hpp` |
| `servers/rendering/shader_expression` | 373 | — | `Renderer/Source/Shaders/ShaderExpression.cpp`, `Renderer/Source/Shaders/ShaderExpression.hpp` (on Godot's Expression since REN-6 checkpoint 1, step 7, part 3; Phase A's had its own evaluator) |
| `servers/rendering/shader_include_db` | 167 | — | `Renderer/Source/Shaders/ShaderIncludeDb.cpp`, `Renderer/Source/Shaders/ShaderIncludeDb.hpp` |
| `servers/rendering/shader_language` | 13,631 | +312 −201 | `Renderer/Source/Shaders/ShaderLanguage.cpp`, `Renderer/Source/Shaders/ShaderLanguage.hpp` |
| `servers/rendering/shader_preprocessor` | 1,718 | +61 −42 | `Renderer/Source/Shaders/ShaderPreprocessor.cpp`, `Renderer/Source/Shaders/ShaderPreprocessor.hpp` |
| `servers/rendering/shader_types` | 626 | +19 −16 | `Renderer/Source/Shaders/ShaderTypes.cpp`, `Renderer/Source/Shaders/ShaderTypes.hpp` |
| `servers/rendering/shader_warnings` | 242 | — | `Renderer/Source/Shaders/ShaderWarnings.cpp`, `Renderer/Source/Shaders/ShaderWarnings.hpp` |
| `servers/rendering/storage/ltc/ltc_lut1.dds`, `…/ltc_lut2.dds`, `servers/rendering/storage/make_ltc_lut.py` | 25 | — | `Renderer/Source/Storage/Ltc/` (the area lights' two tables, unchanged), `Renderer/Bake/MakeLtcLut.cmake` (the script's header, written at build time; since step 6, part 4) |
| `servers/rendering/storage/material_storage` | 104 | — | `Renderer/Source/Storage/RendererMaterialStorage.hpp` |
| `servers/rendering/storage/mesh_storage` | 789 | +7 −2 | `Renderer/Source/Storage/RendererMeshStorage.cpp`, `Renderer/Source/Storage/RendererMeshStorage.hpp` |
| `servers/rendering/storage/render_data` | 89 | — | `Renderer/Source/Storage/RenderData.hpp` (since step 6, part 2; the `.cpp` holds only bindings, deleted) |
| `servers/rendering/storage/render_scene_buffers` | 197 | — | `Renderer/Source/Storage/RenderSceneBuffers.hpp` |
| `servers/rendering/storage/render_scene_data` | 94 | — | `Renderer/Source/Storage/RenderSceneData.hpp` |
| `servers/rendering/storage/texture_storage` | 218 | +4 −0 | `Renderer/Source/Storage/RendererTextureStorage.hpp` |
| `servers/rendering/storage/utilities` | 261 | — | `Renderer/Source/Storage/RendererUtilities.cpp`, `Renderer/Source/Storage/RendererUtilities.hpp` |
| `servers/rendering/storage/variant_converters` | 320 | — | `Renderer/Source/Storage/VariantConverters.hpp` |

#### REN-6 · checkpoint 2 · Scene culling

Goes to `Renderer/Source/Scene`. `renderer_geometry_instance` came forward to checkpoint 1 (step 6, part 2) with the scene render interface, which makes the instances. Mesh LOD selection and the instancing of repeated elements are in `render_forward_clustered` (listed in checkpoint 1); they are ported and checked here.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `core/math/dynamic_bvh` | 922 | +128 −120 | `Renderer/Source/Scene/DynamicBvh.cpp`, `Renderer/Source/Scene/DynamicBvh.hpp` (whole since step 1) |
| `modules/raycast/raycast_occlusion_cull` | 868 | — | `Renderer/Source/Scene/RaycastOcclusionCull.cpp`, `Renderer/Source/Scene/RaycastOcclusionCull.hpp` (whole since step 2, on Embree 4.4.0 built as Godot builds it; its scenes built by Core's pool, D159) |
| `servers/rendering/renderer_geometry_instance` | 302 | +1 −1 | `Renderer/Source/Scene/RenderGeometryInstance.cpp`, `Renderer/Source/Scene/RenderGeometryInstance.hpp` |
| `servers/rendering/renderer_scene_cull` | 6,005 | +127 −98 | `Renderer/Source/Scene/RendererSceneCull.cpp`, `Renderer/Source/Scene/RendererSceneCull.hpp` (the scene's state since step 3, on a pair of trees per render cell, D160; the frame comes in step 5), `Renderer/Source/Scene/SceneCull.cpp`, `Renderer/Source/Scene/SceneCull.hpp`, `Renderer/Source/Scene/SceneRenderer.cpp` (Phase A's frame until step 5: `render_camera`'s camera data since checkpoint 1, step 6, part 4; since part 5, `render_camera`, `_render_scene` and `_render_get_environment` for the viewports' calls, one camera per viewport and one scenario, D136) |
| `servers/rendering/renderer_scene_occlusion_cull` | 437 | — | `Renderer/Source/Scene/RendererSceneOcclusionCull.cpp`, `Renderer/Source/Scene/RendererSceneOcclusionCull.hpp` (whole since step 2) |
| `servers/rendering/rendering_light_culler` | 1,507 | +35 −124 | — |

#### REN-6 · checkpoint 3 · Clusters, lights and shadows

Goes to `Renderer/Source/Scene`, `Renderer/Source/Storage`. `storage_rd/light_storage`'s static format functions came forward to checkpoint 1 (step 6, part 3) with the pipelines the forward renderer compiles ahead, which name the framebuffer formats of the passes that draw into the light storage's textures.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `servers/rendering/renderer_rd/cluster_builder_rd` | 1,030 | — | — |
| `servers/rendering/renderer_rd/shaders/area_lights_inc.glsl` | 397 | +3 −3 | `Renderer/Source/Shaders/Scene/area_lights_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/cluster_data_inc.glsl` | 3 | — | `Renderer/Source/Shaders/Scene/cluster_data_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/cluster_debug.glsl` | 115 | — | — |
| `servers/rendering/renderer_rd/shaders/cluster_render.glsl` | 163 | +29 −30 | — |
| `servers/rendering/renderer_rd/shaders/cluster_store.glsl` | 119 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/cube_to_dp.glsl` | 81 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/shadow_frustum.glsl` | 41 | — | — |
| `servers/rendering/renderer_rd/shaders/light_data_inc.glsl` | 93 | +2 −1 | `Renderer/Source/Shaders/Scene/light_data_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/scene_forward_lights_inc.glsl` | 1,451 | +11 −13 | `Renderer/Source/Shaders/Scene/scene_forward_lights_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/scene_forward_vertex_lights_inc.glsl` | 83 | — | `Renderer/Source/Shaders/Scene/scene_forward_vertex_lights_inc.glsl` |
| `servers/rendering/renderer_rd/storage_rd/light_storage` | 4,138 | +51 −9 | `Renderer/Source/Storage/LightStorage.cpp`, `Renderer/Source/Storage/LightStorage.hpp` (the static format functions, brought forward to checkpoint 1, step 6, part 3), `Renderer/Source/Scene/RenderForwardClustered.cpp`, `Renderer/Source/Scene/SceneCull.cpp` (Phase A's directional light) |
| `servers/rendering/storage/light_storage` | 217 | +4 −0 | — |

#### REN-6 · checkpoint 4 · Sky, fog and GI

Goes to `Renderer/Source/Environment`. `storage/environment_storage` came forward to checkpoint 1 (step 6, part 2) with the scene render interface, which holds it, and is in `Renderer/Source/Storage`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `scene/resources/3d/sky_material` | 1,078 | — | — |
| `servers/rendering/environment/renderer_fog` | 54 | — | — |
| `servers/rendering/environment/renderer_gi` | 92 | — | — |
| `servers/rendering/renderer_rd/environment/fog` | 1,608 | — | — |
| `servers/rendering/renderer_rd/environment/gi` | 5,181 | +32 −22 | — |
| `servers/rendering/renderer_rd/environment/sky` | 2,088 | +218 −162 | — |
| `servers/rendering/renderer_rd/shaders/effects/cube_to_octmap.glsl` | 39 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/octmap_downsampler.glsl` | 78 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/octmap_filter.glsl` | 258 | +2 −2 | — |
| `servers/rendering/renderer_rd/shaders/effects/octmap_roughness.glsl` | 87 | +1 −1 | — |
| `servers/rendering/renderer_rd/shaders/effects/octmap_roughness_inc.glsl` | 49 | — | — |
| `servers/rendering/renderer_rd/shaders/environment/gi.glsl` | 789 | +3 −3 | — |
| `servers/rendering/renderer_rd/shaders/environment/sdfgi_debug.glsl` | 183 | — | — |
| `servers/rendering/renderer_rd/shaders/environment/sdfgi_debug_probes.glsl` | 243 | — | — |
| `servers/rendering/renderer_rd/shaders/environment/sdfgi_direct_light.glsl` | 575 | — | — |
| `servers/rendering/renderer_rd/shaders/environment/sdfgi_integrate.glsl` | 621 | +3 −3 | — |
| `servers/rendering/renderer_rd/shaders/environment/sdfgi_preprocess.glsl` | 1,064 | — | — |
| `servers/rendering/renderer_rd/shaders/environment/sky.glsl` | 318 | +3 −1 | — |
| `servers/rendering/renderer_rd/shaders/environment/volumetric_fog.glsl` | 303 | +3 −3 | — |
| `servers/rendering/renderer_rd/shaders/environment/volumetric_fog_process.glsl` | 889 | +3 −4 | — |
| `servers/rendering/renderer_rd/shaders/environment/voxel_gi.glsl` | 710 | — | — |
| `servers/rendering/renderer_rd/shaders/environment/voxel_gi_debug.glsl` | 184 | — | — |
| `servers/rendering/renderer_rd/shaders/environment/voxel_gi_sdf.glsl` | 180 | — | — |
| `servers/rendering/renderer_rd/shaders/giprobe_write.glsl` | 275 | — | — |
| `servers/rendering/renderer_rd/shaders/scene_forward_gi_inc.glsl` | 242 | +2 −2 | `Renderer/Source/Shaders/Scene/scene_forward_gi_inc.glsl` |
| `servers/rendering/storage/environment_storage` | 1,282 | — | `Renderer/Source/Storage/RendererEnvironmentStorage.cpp`, `Renderer/Source/Storage/RendererEnvironmentStorage.hpp` |

#### REN-6 · checkpoint 5 · Effects, antialiasing and upscaling

Goes to `Renderer/Source/Effects`. `storage/camera_attributes_storage` and `storage/compositor_storage` came forward to checkpoint 1 (step 6, part 2) with the scene renderer, which reads the one and holds the other, and are in `Renderer/Source/Storage`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `servers/rendering/renderer_rd/effects/bokeh_dof` | 623 | — | — |
| `servers/rendering/renderer_rd/effects/copy_effects` | 1,887 | +4 −11 | — |
| `servers/rendering/renderer_rd/effects/debug_effects` | 475 | — | — |
| `servers/rendering/renderer_rd/effects/fsr` | 201 | — | — |
| `servers/rendering/renderer_rd/effects/fsr2` | 1,076 | — | — |
| `servers/rendering/renderer_rd/effects/luminance` | 371 | — | — |
| `servers/rendering/renderer_rd/effects/motion_vectors_store` | 157 | — | — |
| `servers/rendering/renderer_rd/effects/resolve` | 252 | — | — |
| `servers/rendering/renderer_rd/effects/roughness_limiter` | 140 | — | — |
| `servers/rendering/renderer_rd/effects/smaa` | 383 | +8 −4 | — |
| `servers/rendering/renderer_rd/effects/spatial_upscaler` | 45 | — | — |
| `servers/rendering/renderer_rd/effects/ss_effects` | 2,538 | +196 −0 | — |
| `servers/rendering/renderer_rd/effects/taa` | 190 | — | — |
| `servers/rendering/renderer_rd/effects/tone_mapper` | 619 | — | `Renderer/Source/Effects/ToneMapper.cpp`, `Renderer/Source/Effects/ToneMapper.hpp` (whole, brought forward to checkpoint 1, step 6, part 4) |
| `servers/rendering/renderer_rd/effects/vrs` | 230 | +4 −4 | — |
| `servers/rendering/renderer_rd/shaders/bicubic_filter_inc.glsl` | 58 | +58 −0 | `Renderer/Source/Shaders/Scene/bicubic_filter_inc.glsl` (from REN-14: the 4.8 scene shader includes it; lightmaps use it in 14b) |
| `servers/rendering/renderer_rd/shaders/effects/bokeh_dof.glsl` | 230 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/bokeh_dof_inc.glsl` | 42 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/copy.glsl` | 294 | +2 −2 | — |
| `servers/rendering/renderer_rd/shaders/effects/copy_to_fb.glsl` | 194 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_accumulate_pass.glsl` | 8 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_autogen_reactive_pass.glsl` | 8 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_compute_luminance_pyramid_pass.glsl` | 7 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_depth_clip_pass.glsl` | 8 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_lock_pass.glsl` | 7 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_rcas_pass.glsl` | 7 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_reconstruct_previous_depth_pass.glsl` | 8 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr2/fsr2_tcr_autogen_pass.glsl` | 8 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/fsr_upscale.glsl` | 175 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/luminance_reduce.glsl` | 82 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/motion_vector_inc.glsl` | 6 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/motion_vectors.glsl` | 98 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/motion_vectors_store.glsl` | 32 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/resolve.glsl` | 236 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/roughness_limiter.glsl` | 70 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/screen_space_contact_shadows.glsl` | 235 | +235 −0 | — |
| `servers/rendering/renderer_rd/shaders/effects/screen_space_reflection.glsl` | 329 | +1 −1 | — |
| `servers/rendering/renderer_rd/shaders/effects/screen_space_reflection_downsample.glsl` | 59 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/screen_space_reflection_filter.glsl` | 131 | +1 −1 | — |
| `servers/rendering/renderer_rd/shaders/effects/screen_space_reflection_hiz.glsl` | 45 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/screen_space_reflection_resolve.glsl` | 99 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/smaa_blending.glsl` | 145 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/smaa_edge_detection.glsl` | 120 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/smaa_weight_calculation.glsl` | 376 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/specular_merge.glsl` | 80 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/ss_effects_downsample.glsl` | 224 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/ssao.glsl` | 481 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/ssao_blur.glsl` | 154 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/ssao_importance_map.glsl` | 123 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/ssao_interleave.glsl` | 119 | +1 −1 | — |
| `servers/rendering/renderer_rd/shaders/effects/ssil.glsl` | 440 | +2 −2 | — |
| `servers/rendering/renderer_rd/shaders/effects/ssil_blur.glsl` | 144 | +1 −1 | — |
| `servers/rendering/renderer_rd/shaders/effects/ssil_importance_map.glsl` | 125 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/ssil_interleave.glsl` | 122 | +1 −1 | — |
| `servers/rendering/renderer_rd/shaders/effects/subsurface_scattering.glsl` | 189 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/taa_resolve.glsl` | 385 | — | — |
| `servers/rendering/renderer_rd/shaders/effects/tonemap.glsl` | 955 | — | `Renderer/Source/Shaders/BuiltIn/tonemap.glsl` (the `ToneMapper`'s four variants that are not multiview since checkpoint 1, step 6, part 4) |
| `servers/rendering/renderer_rd/shaders/effects/vrs.glsl` | 93 | — | — |
| `servers/rendering/renderer_rd/shaders/scene_forward_aa_inc.glsl` | 58 | — | `Renderer/Source/Shaders/Scene/scene_forward_aa_inc.glsl` |
| `servers/rendering/storage/camera_attributes_storage` | 316 | — | `Renderer/Source/Storage/RendererCameraAttributes.cpp`, `Renderer/Source/Storage/RendererCameraAttributes.hpp` |
| `servers/rendering/storage/compositor_storage` | 291 | — | `Renderer/Source/Storage/RendererCompositorStorage.cpp`, `Renderer/Source/Storage/RendererCompositorStorage.hpp` |

#### REN-6 · checkpoint 6 · Decals, particles, skeletons, trails, streaming

Goes to `Renderer/Source/Storage`, `Renderer/Source/Effects`. From `trail_3d` and `line_base_3d` the mesh and update code comes over, not the nodes.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `modules/texture_streaming/texture_streaming` | 1,571 | +1571 −0 | — |
| `scene/3d/line_base_3d` | 120 | +120 −0 | — |
| `scene/3d/trail_3d` | 1,259 | +1259 −0 | — |
| `scene/resources/particle_process_material` | 3,432 | +19 −8 | — |
| `servers/rendering/renderer_rd/effects/sort_effects` | 186 | — | — |
| `servers/rendering/renderer_rd/shaders/decal_data_inc.glsl` | 17 | — | `Renderer/Source/Shaders/Scene/decal_data_inc.glsl` |
| `servers/rendering/renderer_rd/shaders/effects/sort.glsl` | 205 | — | — |
| `servers/rendering/renderer_rd/shaders/particles.glsl` | 678 | — | — |
| `servers/rendering/renderer_rd/shaders/particles_copy.glsl` | 354 | +8 −4 | — |
| `servers/rendering/renderer_rd/shaders/scene_forward_streaming_inc.glsl` | 24 | +24 −0 | `Renderer/Source/Shaders/Scene/scene_forward_streaming_inc.glsl` (from REN-14: the 4.8 scene shader includes it; streaming is REN-6 checkpoint 6) |
| `servers/rendering/renderer_rd/shaders/skeleton.glsl` | 313 | — | — |
| `servers/rendering/renderer_rd/storage_rd/particles_storage` | 2,699 | +16 −10 | — |
| `servers/rendering/storage/particles_storage` | 143 | — | — |

#### REN-6 · checkpoint 7 · Ubershaders and pipeline compiles

Goes to `Renderer/Source/Shaders`. `pipeline_hash_map_rd` came forward to checkpoint 1 (step 6, part 1) with the scene shader, which keeps its pipelines in one.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `servers/rendering/renderer_rd/pipeline_deferred_rd` | 131 | — | — |
| `servers/rendering/renderer_rd/pipeline_hash_map_rd` | 242 | — | `Renderer/Source/Shaders/PipelineHashMapRd.hpp` |

#### REN-7 · 2D canvas

Goes to `Renderer/Source/Canvas`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `servers/rendering/renderer_canvas_cull` | 3,260 | — | — |
| `servers/rendering/renderer_canvas_render` | 699 | +1 −3 | — |
| `servers/rendering/renderer_rd/renderer_canvas_render_rd` | 4,135 | +6 −3 | — |
| `servers/rendering/renderer_rd/shaders/canvas.glsl` | 860 | — | — |
| `servers/rendering/renderer_rd/shaders/canvas_occlusion.glsl` | 130 | — | — |
| `servers/rendering/renderer_rd/shaders/canvas_sdf.glsl` | 179 | — | — |
| `servers/rendering/renderer_rd/shaders/canvas_uniforms_inc.glsl` | 203 | — | — |

#### TXT-1 · Text

Goes to `Text/Source`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `core/string/optimized_translation` | 465 | +55 −43 | — |
| `core/string/translation` | 387 | — | — |
| `core/string/translation_domain` | 678 | — | — |
| `core/string/translation_server` | 964 | — | — |
| `modules/text_server_adv/icu_data/icudata_stub` | 63 | — | — |
| `modules/text_server_adv/script_iterator` | 273 | +2 −0 | — |
| `modules/text_server_adv/text_server_adv` | 9,684 | +106 −21 | — |
| `modules/text_server_adv/thorvg_svg_in_ot` | 456 | +2 −0 | — |
| `servers/text/text_server` | 3,180 | +13 −5 | — |
| `servers/text/text_server_dummy` | 129 | +1 −0 | — |

#### AUD-3 · Server and streams

Goes to `Audio/Source/Server`. From `audio_stream_player_3d` only the attenuation, panning and Doppler math comes over, not the node. Generator, polyphonic, randomizer and microphone streams wait for the owner ([[Godot parity table (Engine)#Next to the ported modules]]).

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `modules/mp3/audio_stream_mp3` | 511 | +25 −32 | — |
| `modules/vorbis/audio_stream_ogg_vorbis` | 914 | +6 −17 | — |
| `scene/3d/audio_stream_player_3d` | 1,204 | +31 −33 | — |
| `scene/resources/audio/audio_stream` | 576 | +576 −0 | — |
| `scene/resources/audio/audio_stream_generator` | 354 | +354 −0 | — |
| `scene/resources/audio/audio_stream_microphone` | 238 | +238 −0 | — |
| `scene/resources/audio/audio_stream_polyphonic` | 491 | +491 −0 | — |
| `scene/resources/audio/audio_stream_randomizer` | 560 | +560 −0 | — |
| `scene/resources/audio/audio_stream_wav` | 1,572 | +1572 −0 | — |
| `servers/audio/audio_bus_layout` | 229 | +229 −0 | — |
| `servers/audio/audio_driver` | 424 | +424 −0 | — |
| `servers/audio/audio_driver_dummy` | 235 | +1 −1 | — |
| `servers/audio/audio_effect` | 122 | +2 −2 | — |
| `servers/audio/audio_filter_sw` | 385 | — | — |
| `servers/audio/audio_frame` | 152 | +152 −0 | — |
| `servers/audio/audio_rb_resampler` | 446 | +2 −2 | — |
| `servers/audio/audio_server` | 2,371 | +142 −609 | — |
| `servers/audio/audio_server_constants` | 46 | +46 −0 | — |
| `servers/audio/audio_server_enums` | 57 | +57 −0 | — |
| `servers/audio/audio_server_types` | 44 | +44 −0 | — |

#### AUD-3 · Effects

Goes to `Audio/Source/Effects`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `servers/audio/effects/audio_effect_amplify` | 151 | — | — |
| `servers/audio/effects/audio_effect_capture` | 218 | +1 −1 | — |
| `servers/audio/effects/audio_effect_chorus` | 493 | +5 −5 | — |
| `servers/audio/effects/audio_effect_compressor` | 317 | +3 −20 | — |
| `servers/audio/effects/audio_effect_delay` | 440 | +2 −2 | — |
| `servers/audio/effects/audio_effect_distortion` | 273 | +2 −2 | — |
| `servers/audio/effects/audio_effect_eq` | 234 | +1 −1 | — |
| `servers/audio/effects/audio_effect_filter` | 356 | +14 −0 | — |
| `servers/audio/effects/audio_effect_hard_limiter` | 248 | +1 −1 | — |
| `servers/audio/effects/audio_effect_limiter` | 212 | — | — |
| `servers/audio/effects/audio_effect_panner` | 140 | +12 −2 | — |
| `servers/audio/effects/audio_effect_phaser` | 264 | +5 −5 | — |
| `servers/audio/effects/audio_effect_pitch_shift` | 483 | +1 −1 | — |
| `servers/audio/effects/audio_effect_record` | 391 | +2 −2 | — |
| `servers/audio/effects/audio_effect_reverb` | 296 | — | — |
| `servers/audio/effects/audio_effect_spectrum_analyzer` | 357 | — | — |
| `servers/audio/effects/audio_effect_stereo_enhance` | 228 | — | — |
| `servers/audio/effects/eq_filter` | 299 | — | — |
| `servers/audio/effects/reverb_filter` | 455 | +1 −1 | — |

#### AUD-3 · Drivers

Goes to `Audio/Source/Drivers`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `drivers/alsa/audio_driver_alsa` | 448 | +4 −5 | — |
| `drivers/coreaudio/audio_driver_coreaudio` | 926 | +83 −14 | — |
| `drivers/pulseaudio/audio_driver_pulseaudio` | 997 | +10 −5 | — |
| `drivers/wasapi/audio_driver_wasapi` | 1,182 | +61 −60 | — |

#### ANIM-1 · Animation

Goes to `Animation/Source`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `scene/animation/animation_blend_space_1d` | 792 | +8 −0 | — |
| `scene/animation/animation_blend_space_2d` | 1,183 | +48 −1 | — |
| `scene/animation/animation_blend_tree` | 2,511 | +70 −0 | — |
| `scene/animation/animation_mixer` | 3,143 | +35 −18 | — |
| `scene/animation/animation_node_state_machine` | 2,268 | +1 −1 | — |
| `scene/animation/animation_tree` | 1,754 | +43 −20 | — |
| `scene/animation/easing_equations` | 444 | — | — |
| `scene/resources/animation` | 7,582 | +559 −159 | — |
| `scene/resources/animation_library` | 252 | +1 −1 | — |

#### IMP-4 · Mesh LODs at import

Goes to `Importer/Source/Gltf`.

| Godot file | Lines | 4.8 diff | Runic today |
| :---- | ----: | ----: | :---- |
| `scene/resources/3d/importer_mesh` | 1,725 | +1 −5 | `Importer/Public/ImporterMesh.hpp`, `Importer/Source/Gltf/ImporterMesh.cpp` (IMP-4) |

Two small parts come from elsewhere, so that a glTF reaches ImporterMesh as Godot hands it over and its LODs are kept as an ArrayMesh keeps them: the unused-vertex removal of `modules/gltf/gltf_document.cpp` (Runic reads glTF with fastgltf, not with Godot's glTF module) in `Importer/Source/Gltf/GltfImport.cpp`, and the LOD rules of `servers/rendering/rendering_server.cpp` (`mesh_create_surface_data_from_arrays`) as `LodsAsStored`.

#### Taken along: Godot's core, platform, test and glue files

What the ported modules call outside their own folders: Godot's templates, math, variants, errors and profiling, the platform code a call reaches, the tests that came with a port, and Godot's own glue for a third-party library. A row's file is not ported whole: only what the Runic file names (its origin line) is taken, so these rows are not counted in the table above. They were found by their origin lines on 29 December 2026 (REN-6 checkpoint 1, step 6, part 3), when `sort_array` came; the files before it had come without a row.

| Godot file | Lines | 4.8 diff | Runic today | Brought by |
| :---- | ----: | ----: | :---- | :---- |
| `core/crypto/crypto_core` | 443 | +208 −137 | `Core/Public/CryptoCore.hpp`, `Core/Source/Crypto/CryptoCore.cpp` | REN-6 checkpoint 1, step 4 |
| `core/error/error_list` | 187 | — | `Renderer/Source/Device/ErrorChecks.hpp` (the error names) | REN-6 checkpoint 1, step 3 |
| `core/error/error_macros` | 1,134 | +22 −4 | `Renderer/Source/Device/ErrorChecks.hpp` (the macros the ported files call), `Renderer/Source/Storage/RendererMeshStorage.cpp` (a warning) | REN-6 checkpoint 1, step 3 |
| `core/math/aabb` | 964 | +7 −3 | `Renderer/Source/Scene/SceneMath.hpp` (`has_surface`, `get_longest_axis_size`, `grow_by`, `project_range_in_plane`, `quantize`; Math's own are in slice 14a's table) | REN-6 checkpoint 2, step 1 |
| `core/math/basis` | 1,408 | +5 −5 | `Renderer/Source/Scene/SceneMath.hpp` (the axis and angle since REN-3; `inverse` with its check of a zero determinant, `orthonormalized` and `looking_at` since REN-6 checkpoint 2, step 1) | REN-3 (Phase A), REN-6 checkpoint 2, step 1 |
| `core/math/color` | 939 | +28 −26 | `Renderer/Public/Color.hpp`, `Renderer/Source/Scene/SceneMath.hpp` (the sRGB conversions) | REN-6 checkpoint 1, step 5, part 4 |
| `core/math/expression` | 1,780 | +4 −12 | `Renderer/Source/Shaders/Expression.hpp`, `Renderer/Source/Shaders/Expression.cpp` (the parser and the execution of what `ShaderExpression`'s tokens make; the scripts' tokenizer and the nodes only it makes are left out, D153) | REN-6 checkpoint 1, step 7, part 3 |
| `core/math/geometry_3d` | 1,848 | +101 −101 | `Renderer/Source/Scene/SceneMath.hpp` (`compute_convex_mesh_points`) | REN-6 checkpoint 2, step 1 |
| `core/math/math_defs` | 160 | +6 −6 | `Core/Public/Image.hpp` (its constants) | REN-6 checkpoint 1, step 3 |
| `core/math/math_funcs` | 1,017 | +96 −74 | `Renderer/Source/Scene/SceneMath.hpp` (`lerp` and `smoothstep` since REN-3; `fposmodp`, and `deg_to_rad` and `rad_to_deg` in float and double, since REN-6 checkpoint 2, step 1) | REN-3 (Phase A), REN-6 checkpoint 2, step 1 |
| `core/math/math_funcs_binary` | 188 | +6 −6 | `Renderer/Source/Scene/Material.hpp` (`floor_log2`, `get_num_bits`) | REN-6 checkpoint 1, step 6, part 6 |
| `core/math/plane` | 341 | — | `Renderer/Source/Scene/SceneMath.hpp` (`normalized`, `intersect_3`) | REN-6 checkpoint 2, step 1 |
| `core/math/projection` | 1,288 | +114 −1 | `Renderer/Source/Scene/SceneMath.hpp` (the functions the renderer calls since REN-3; `set_orthogonal` with an aspect, `set_frustum` both ways, `get_projection_planes`, `get_endpoints` and `get_viewport_half_extents` since REN-6 checkpoint 2, step 1; the point transform `xform` since step 2; Math's own are in slice 14a's table) | REN-3 (Phase A), REN-14, REN-6 checkpoint 2, steps 1 and 2 |
| `core/math/rect2i` | 292 | — | `Math/Public/Rect2i.hpp` | REN-6 checkpoint 1, step 3 |
| `core/math/transform_2d` | 572 | — | `Renderer/Public/ShaderValue.hpp` (the layout a shader value stores) | REN-6 checkpoint 1, step 5, part 5 |
| `core/math/transform_3d` | 516 | +3 −3 | `Renderer/Public/ShaderValue.hpp`, `Renderer/Source/Scene/SceneMath.hpp` (the point, plane and box transforms, `inverse`, `affine_inverse`, `orthonormalized`, `looking_at` and `set_look_at` since REN-6 checkpoint 2, step 1) | REN-6 checkpoint 1, step 5, part 5; checkpoint 2, step 1 |
| `core/math/transform_interpolator` | 476 | — | `Renderer/Source/Scene/TransformInterpolator.cpp`, `Renderer/Source/Scene/TransformInterpolator.hpp` (whole) | REN-6 checkpoint 1, step 5, part 6 |
| `core/math/vector2` | 579 | +23 −21 | `Renderer/Source/Scene/SceneMath.hpp` (`min` and `max`, component-wise and with a scalar, since REN-6 checkpoint 2, step 2; Math's own are in slice 14a's table) | REN-6 checkpoint 2, step 2 |
| `core/math/vector3` | 767 | +15 −18 | `Renderer/Source/Scene/SceneMath.hpp` (the octahedral encoding and decoding since REN-3; normalization, `get_any_perpendicular` and the unary minus since REN-6 checkpoint 2, step 1) | REN-3 (Phase A), REN-6 checkpoint 2, step 1 |
| `core/object/class_db` | 2,731 | +330 −602 | `Renderer/Source/Scene/Material.cpp` (`get_property_list`'s order: a class's properties after its parent's) | REN-6 checkpoint 1, step 6, part 6 |
| `core/object/editor_language` | 238 | +238 −0 | `Renderer/Source/Shaders/EditorLanguage.hpp` (the code completion's types) | REN-6 checkpoint 1, step 4, part 3 |
| `core/object/object` | 3,827 | +237 −154 | `Renderer/Source/Scene/Material.cpp` (`set`, `get`, `get_property_list`, `property_can_revert`, `property_get_revert`) | REN-6 checkpoint 1, step 6, part 6 |
| `core/object/property_info` | 292 | +59 −46 | `Renderer/Source/Shaders/PropertyInfo.hpp` | REN-14 |
| `core/os/os` | 1,545 | +292 −9 | `Core/Public/CryptoCore.hpp` (`get_entropy`) | REN-6 checkpoint 1, step 4 |
| `core/os/spin_lock` | 132 | — | `Core/Public/SpinLock.hpp` | REN-6 checkpoint 1, step 3 |
| `core/profiling/profiling` | 515 | +22 −26 | `Renderer/Source/Device/ProfileZones.hpp` | REN-6 checkpoint 1, step 3 |
| `core/string/ustring` | 6,669 | +162 −132 | `Renderer/Source/Shaders/ShaderStrings.hpp`, `Renderer/Source/Shaders/ShaderStrings.cpp` (the helpers the shader code calls, over `std::string`; `to_int`, `hex_to_int` and `bin_to_int` whole since REN-6 checkpoint 1, step 7, part 3) | REN-2 (Phase A), REN-14 |
| `core/templates/bin_sorted_array` | 178 | +1 −1 | `Renderer/Source/Scene/BinSortedArray.hpp` (whole but `set_page_pool`: its `PagedArray` is a `std::vector`, as in checkpoint 1) | REN-6 checkpoint 2, step 1 |
| `core/templates/hashfuncs` | 577 | +44 −41 | `Core/Public/HashFunctions.hpp`, `Renderer/Source/Scene/Material.hpp` (`hash_djb2_buffer`, step 6, part 6) | REN-6 checkpoint 1, step 2 |
| `core/templates/paged_allocator` | 179 | — | `Core/Public/PagedAllocator.hpp` | REN-6 checkpoint 1, step 3 |
| `core/templates/rid` | 77 | — | `Core/Public/Rid.hpp` | REN-6 checkpoint 1, step 3 |
| `core/templates/rid_owner` | 568 | +1 −1 | `Core/Public/RidOwner.hpp` | REN-6 checkpoint 1, step 3 |
| `core/templates/self_list` | 244 | +76 −2 | `Renderer/Source/Storage/SelfList.hpp` | REN-6 checkpoint 1, step 5, part 5 |
| `core/templates/sort_array` | 315 | +14 −14 | `Renderer/Source/Storage/SortArray.hpp` (whole, with `core/typedefs.h`' `Comparator`) | REN-6 checkpoint 1, step 6, part 3 |
| `core/typedefs` | 376 | +33 −8 | `Renderer/Source/Storage/SortArray.hpp` (`Comparator`, since REN-6 checkpoint 1, step 6, part 3), `Renderer/Source/Scene/SceneMath.hpp` (`MIN`, `MAX`, `CLAMP`, since checkpoint 2, step 2) | REN-6 checkpoint 1, step 6, part 3; checkpoint 2, step 2 |
| `core/variant/binder_common` | 777 | +68 −69 | `Renderer/Source/Scene/Material.cpp` (`VariantCasterAndValidate`: a bound setter's argument checked and converted) | REN-6 checkpoint 1, step 6, part 6 |
| `core/variant/variant` | 4,611 | +139 −93 | `Renderer/Public/ShaderValue.hpp`, `Renderer/Source/Shaders/ShaderValue.cpp` (the values a shader uniform takes), `Renderer/Source/Scene/Material.cpp` (`can_convert` and `can_convert_strict`, the cases the materials reach, step 6, part 6), `Renderer/Source/Shaders/Expression.cpp` (`booleanize`, step 7, part 3) | REN-6 checkpoint 1, step 5, part 5 |
| `core/variant/variant_op` | 2,475 | +373 −324 | `Renderer/Public/ShaderValue.hpp` (the operators the shader values use), `Renderer/Source/Shaders/Expression.hpp`, `Renderer/Source/Shaders/Expression.cpp` (`evaluate`'s rows for nil, booleans and integers and the evaluators' error texts, step 7, part 3) | REN-6 checkpoint 1, step 5, part 5 |
| `editor/scene/3d/node_3d_editor_gizmos` | 1,483 | +15 −6 | `Renderer/Source/Scene/DebugLayerRenderer.cpp` (`EditorNode3DGizmoPlugin::create_material`: a gizmo's StandardMaterial3D) | REN-6 checkpoint 1, step 6, part 6 |
| `platform/linuxbsd/os_linuxbsd`, `platform/macos/os_macos`, `platform/windows/os_windows` | 6,380 | +229 −133 | `Core/Source/Crypto/Entropy.cpp` (`get_entropy`) | REN-6 checkpoint 1, step 4 |
| `platform/linuxbsd/x11/display_server_x11` | 8,263 | +132 −60 | `Renderer/Source/Device/RenderDevice.cpp` (the device's creation for its windows) | REN-6 checkpoint 1, step 3 |
| `scene/resources/immediate_mesh` | 544 | — | `Renderer/Source/Scene/DebugLayerRenderer.cpp` (`surface_end`'s packing) | REN-6 checkpoint 1, step 5, part 6 |
| `tests/core/crypto/test_aes_context`, `tests/core/crypto/test_hashing_context`, `tests/core/string/test_string` | 2,775 | +31 −1 | `Core/Tests/CryptoCoreTests.cpp` (the AES, hashing and hash text tests) | REN-6 checkpoint 1, step 4 |
| `tests/core/math/test_aabb`, `tests/core/math/test_geometry_3d`, `tests/core/math/test_projection` | 1,382 | — | `Renderer/Tests/SceneMathTests.cpp` (the tests of the functions SceneMath takes) | REN-6 checkpoint 2, step 1 |
| `tests/core/templates/test_rid` | 246 | — | `Core/Tests/RidTests.cpp` | REN-6 checkpoint 1, step 3 |
| `thirdparty/mbedtls/godot/godot_mbedtls_config`, `…/godot_mbedtls_platform`, `…/godot_psa_config`, `…/threading_alt` | 368 | +368 −0 | `Core/Source/Crypto/RunicMbedtlsConfig.h`, `Core/Source/Crypto/MbedtlsPlatform.cpp`, `Core/Source/Crypto/RunicPsaConfig.h`, `Core/Source/Crypto/threading_alt.h` | REN-6 checkpoint 1, step 4 |

### Files not taken

| Godot files | Why |
| :---- | :---- |
| `core/string/optimized_translation.compat.inc`, `core/string/translation_server.compat.inc`, `scene/3d/audio_stream_player_3d.compat.inc`, `scene/animation/animation_blend_space_1d.compat.inc`, `scene/animation/animation_blend_space_2d.compat.inc`, `scene/animation/animation_mixer.compat.inc`, `scene/animation/animation_node_extension`, `scene/animation/animation_player.compat.inc`, `scene/animation/animation_tree.compat.inc`, `scene/resources/animation.compat.inc`, `scene/resources/audio/audio_stream_polyphonic.compat.inc`, `servers/audio/effects/audio_effect_spectrum_analyzer.compat.inc`, `…/renderer_rd/storage_rd/render_scene_buffers_rd.compat.inc`, `…/rendering_device.compat.inc`, `…/storage/render_data_extension`, `servers/text/text_server.compat.inc`, `servers/text/text_server_extension` | Not taken: script compatibility and extensions |
| `drivers/alsa/asound-so_wrap`, `drivers/pulseaudio/pulse-so_wrap` | Not taken: generated loaders of the system libraries; the contract decides whether to link, load or generate them again |
| `modules/raycast/register_types`, `modules/text_server_adv/register_types`, `modules/texture_streaming/register_types` | Not taken: module registration (the scene renderer makes the raycast module's occlusion culling, REN-6 checkpoint 2, step 2) |
| `modules/raycast/lightmap_raycaster_embree`, `modules/raycast/static_raycaster_embree` | Later: the raycast module's other ray casters, built for the editor only (`TOOLS_ENABLED`): the lightmapper's (with the parity table's Lightmapper row, 77+) and `StaticRaycaster`, which nothing in Godot 4.8 calls (`core/math/static_raycaster`'s `create` is its only door); found missing from this map at REN-6 checkpoint 2, step 2 |
| `scene/animation/animation_player`, `scene/animation/root_motion_view`, `scene/animation/tween` | Not taken: nodes; the AnimationMixer and the graph carry the runtime |
| `…/dummy/environment/fog`, `…/dummy/environment/gi`, `…/dummy/rasterizer_canvas_dummy`, `…/dummy/rasterizer_dummy`, `…/dummy/rasterizer_scene_dummy`, `…/dummy/storage/light_storage`, `…/dummy/storage/material_storage`, `…/dummy/storage/mesh_storage`, `…/dummy/storage/particles_storage`, `…/dummy/storage/texture_storage`, `…/dummy/storage/utilities` | Not taken: the headless build links no renderer |
| `…/renderer_rd/effects/metal_fx` | Later: Metal (77+) |
| `…/renderer_rd/forward_mobile/render_forward_mobile`, `…/renderer_rd/forward_mobile/scene_shader_forward_mobile`, `…/renderer_rd/shaders/effects/blur_raster.glsl`, `…/renderer_rd/shaders/effects/blur_raster_inc.glsl`, `…/renderer_rd/shaders/effects/bokeh_dof_raster.glsl`, `…/renderer_rd/shaders/effects/luminance_reduce_raster.glsl`, `…/renderer_rd/shaders/effects/luminance_reduce_raster_inc.glsl`, `…/renderer_rd/shaders/effects/octmap_downsampler_raster.glsl`, `…/renderer_rd/shaders/effects/octmap_filter_raster.glsl`, `…/renderer_rd/shaders/effects/octmap_roughness_raster.glsl`, `…/renderer_rd/shaders/effects/resolve_raster.glsl`, `…/renderer_rd/shaders/effects/tonemap_mobile.glsl`, `…/renderer_rd/shaders/forward_mobile/scene_forward_mobile.glsl`, `…/renderer_rd/shaders/forward_mobile/scene_forward_mobile_inc.glsl` | Excluded: the Mobile renderer |
| `…/rendering_device_binds`, `…/rendering_method`, `…/rendering_server`, `…/rendering_server.compat.inc`, `…/rendering_server_default`, `…/rendering_server_globals`, `…/rendering_server_types` | Not taken as a file: the RenderingServer API and bindings; the logic a technique needs from it comes with that technique (the surface packing, with `rendering_server_types`' `SurfaceData` and `MeshInfo`: `Renderer/Source/Storage/SurfaceArrays.cpp`, REN-6 checkpoint 1, step 5, part 6; its `ShaderNativeSourceCode` with ShaderRD, `Renderer/Source/Shaders/ShaderRd.hpp`, step 4; its `TextureInfo` with the texture storage's base, `Renderer/Source/Storage/RendererTextureStorage.hpp`, step 5, part 3; its `RenderInfo` with the scene render interface, `Renderer/Source/Scene/RendererSceneRender.hpp`, step 6, part 2; its `BlitToScreen` and `get_splash_stretched_screen_rect` with the compositor, `Renderer/Source/Scene/RendererCompositor.hpp`, step 6, part 5; `rendering_server_default`'s `_init` order and `_draw` frame in the scene renderer, `Renderer/Source/Scene/SceneRenderer.cpp`, step 6, part 5; its `shader_create_from_code`, `material_create_from_shader` and `_free` with the scene resources, `Renderer/Source/Scene/Shader.cpp`, step 6, part 6) |

`…/` is `servers/rendering/`.

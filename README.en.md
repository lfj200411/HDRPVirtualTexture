# Implementing Adaptive Virtual Texture in HDRP

[![中文](https://img.shields.io/badge/_%E4%B8%AD%E6%96%87-available-green)](README.md)
[![English](https://img.shields.io/badge/_English-current-blue)](README.en.md)

![Adaptive virtual texture page boundaries on HDRP terrain](Docs/image.png)

### Summary

Now that the project has shipped, I finally have time to revisit the work and write down what I learned implementing adaptive virtual texturing (AVT). I've also open-sourced the core implementation in the hope that it sparks discussion and encourages others to share what they've learned.

- <https://github.com/lfj200411/HDRPVirtualTexture>

### Overview

If you're new to virtual texturing, the references at the end are a good place to start.

Ka Chen's adaptive virtual textures make virtual texturing practical for much larger worlds. Take a conventional virtual texture for a 2 km × 2 km terrain at 256 texels per meter. It needs a 2K × 2K indirection texture to look up physical pages. At mip 0, each texel in the indirection texture represents a one-meter square and points to a 256 × 256 physical page. At mip 1, each texel covers a two-meter square, so the indirection texture at that mip is 1K × 1K. Each texel in the indirection texture stores an entry that identifies a physical page by its index in the atlas.

The table grows quickly as the terrain gets larger or the texel density increases. A 16 km × 16 km terrain at 256 texels per meter already needs a 16K × 16K indirection texture. At 1,024 texels per meter, a physical page covers only 0.25 meters along each side.

![How conventional virtual texturing indexes physical pages](Docs/image-9.png)

AVT treats the virtual images themselves as allocations in a dynamic atlas. In Chen's design, the runtime indirection texture is at most 2K × 2K. A virtual image near the camera gets a 256 × 256 grid of entries. With 256 texels per physical page along each axis, that gives a 65,536 × 65,536 virtual image. Mapping it onto a 64-meter sector gives 1,024 texels per meter.

A sector farther away only gets a 128 × 128 allocation. It won't sample the finest mip, so there is no need to keep the mip 0 entries. Farther away still, it can start at mip 2 with a 64 × 64 allocation. Resizing each sector's virtual image as the camera moves makes a 2K × 2K atlas sufficient. This implementation uses a 1K × 1K indirection texture.

![Sector allocations in the virtual image atlas](Docs/image-10.png)

There's a limit here. At a base density of 1,024 texels per meter, the coarsest representable level is mip 8, or 4 texels per meter. A 256 × 256 allocation has only one entry left at mip 8, and a 128 × 128 allocation reaches one entry at its local mip 7. I was initially worried this wouldn't cover enough distance. Once I had it running, I found that mip 8 already reached quite far with 8× anisotropic filtering, up to roughly 300–400 meters at 4K. For *Far Cry 4*, mips 0 through 8 take the density from 1,024 down to 4 texels per meter, which transitions well to the distant terrain base color at 2 texels per meter.

![Baked albedo map for distant terrain shown in the Far Cry 5 presentation](Docs/image-23.png)

With page boundaries enabled, you can see that the 2K capture requests finer mips than the 1080p capture.

![Requested page mips at 1080p](Docs/image-1.png)
![Requested page mips at 2K](Docs/image-2.png)

### Implementation details

- **Power-of-two atlas allocation.** These two images show virtual image allocations at different camera positions.

  ![Virtual image allocations at the first camera position](Docs/image-3.png)
  ![Virtual image allocations at the second camera position](Docs/image-4.png)

  - Build a quadtree. Each image can be divided into four subimages, each with one-quarter of the area.
  - An occupied node either holds an image itself or has a descendant that holds a subimage.

    ![Quadtree occupancy for virtual image allocations](Docs/image-5.png)

  - Depth-first traversal keeps allocations of the same size close together.
  - When resizing a virtual image, reuse its existing entries. Chen calls this *remapping*. Remapping involves GPU work, so don't immediately allocate another virtual image in a region the resize has just vacated. One option is to resize at most one sector per frame, at the cost of taking longer to resize them all. Another is to allocate all the new regions first, remap each sector, then free the old regions. That needs more atlas space when a large camera movement causes many sectors to resize at once. Their old and new allocations coexist until the remaps finish.

    ![Remapping indirection entries when resizing a virtual image](Docs/image-6.png)

- **Feedback.**
  - I considered three ways to speed up output page ID deduplication.

    ![Output page ID deduplication](Docs/image-7.png)

    - Deduplicate before unpacking, since each output page ID is already packed into a single `uint32`.
    - Skip IDs equal to zero to reduce calls to `HashSet.Add`, and run the work in a Burst job.
    - Process the IDs in a compute shader and write the results to an `AppendStructuredBuffer`. I didn't try this approach in this implementation.

  - Adding requests to the GPU feedback is a problem that takes both judgment and engineering. I took a simple approach and added mip 8 for every sector. A better approach would predict a few important pages from the camera position and viewing direction to reduce the blur caused by page misses.

    ![Supplemental GPU feedback requests](Docs/image-8.png)
    ![A typical failure case without supplemental feedback when backing up and turning around](Docs/image-9.gif)
    ![The same movement with supplemental feedback](Docs/image-10.gif)

  - The page ID's X and Y coordinates can exceed the 12-bit range. There are two ways to handle this.
    - Keep outputting world-space virtual UVs, but make them relative to a moving origin, for example one that shifts every 512 meters. Add the origin back on the CPU after readback. This is the approach Minjie Zhang implemented for *Earth: Revival*.
    - Output the virtual image atlas UVs directly. These are also the indirection texture UVs. For the 2K indirection texture in *Far Cry*, 11 bits per axis would be enough, though Chen's presentation uses 12.

    ![Page ID coordinate encoding](Docs/image-11.png)
    ![Virtual image atlas coordinates in the feedback](Docs/image-12.png)

  - The mip stored in the indirection texture and feedback is local to the virtual image, not relative to 1,024 texels per meter. Add `8 - virtualPageSizeLog` to the virtual image mip to get the mip relative to that base density. The same distinction matters when sorting pages by mip. The presentation explicitly notes that indirection and feedback use the same coordinate space.

    ![Mip levels for indirection lookups](Docs/image-13.png)
    ![Mip levels stored in the feedback](Docs/image-14.png)

  - The output page ID buffer is reduced to one-eighth of the screen resolution on each axis for two reasons.
    - Neighboring pixels are likely to request the same page, and dithering spreads the pixel samples across frames.

      ![Dithering the feedback sample positions across frames](Docs/image-15.png)

    - At 60 frames per second, with each VT state-machine cycle taking no more than ten frames, a few seconds is enough to sample all pixel positions.

  - The pixel shader that writes to the UAV needs to force early depth-stencil testing. Chen also addresses this in the Q&A.

    ![Early depth-stencil testing for feedback writes](Docs/image-16.png)

    [Microsoft's document on `earlydepthstencil`](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/sm5-attributes-earlydepthstencil) explains why.

- **The HDRP version used in this project doesn't provide a `BeforeGBuffer` injection point.**
  - HDRP lets you insert custom passes at specific stages. The work here needs to happen just before the GBuffer pass. That includes binding the UAV that receives feedback page IDs, enabling the feedback shader keywords, and dispatching the compute shader that remaps the indirection texture.

    ![HDRP custom pass injection points](Docs/image-17.png)

  - [Unity's documentation on custom pass injection points](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@16.0/manual/Custom-Pass-Injection-Points.html)
  - The solution here was to add the missing injection point.

    ![Custom pass dispatch inserted just before the GBuffer pass](Docs/image-18.png)

- **A note on remapping the indirection texture.**
  - Chen's presentation suggests writing the old mip 1 entries into the new mip 0 when increasing the virtual image size. The result is temporarily blurrier until the feedback requests the actual mip 0 pages. My implementation already checks progressively coarser mips when an entry is missing, up to the coarsest available mip. If the mip 0 entry could point directly to a mip 1 physical page, the sampling code might avoid that search. The tradeoff is that the entry would need to store the physical page's mip. The original implementation packs the page ID, mip, and debug data into a `uint32`. This implementation uses only a `uint16`.

- **The eight-UAV limit.**
  - When writing to the indirection texture from a compute shader, Unity reported a maximum of eight UAVs. DirectX 12 can support more. I captured a frame in RenderDoc and confirmed that the bindings worked, so I initially left the loop as it was.
  - **Update:** I split the UAV bindings so no more than eight are bound at once. The error went away.

  ![UAV limit reported when writing the indirection texture](Docs/image-19.png)
  ![UAV bindings captured in RenderDoc](Docs/image-20.png)

- **Sharing constants between C# and HLSL.** SRP Core can generate HLSL from C#, which makes it easier to keep constants in sync. [Unity's documentation on generating shader includes](https://docs.unity3d.com/Packages/com.unity.render-pipelines.core@16.0/manual/generating-shader-includes.html)

  ![Shader constants declared in C#](Docs/image-21.png)
  ![HLSL generated from the C# declarations](Docs/image-22.png)

### Performance tests

- **CPU cost.** In this capture, CPU time did not exceed 0.1 ms. The only GC allocations came from logging.

  ![CPU profiler capture](Docs/image-23.gif)

- **GBuffer pass.**

  ![GBuffer pass with virtual texturing off](Docs/image-24.png)
  ![GBuffer pass with virtual texturing on](Docs/image-25.png)

- **Page baking.** Up to 16 physical pages are baked per frame.

  ![Physical pages baked in a frame](Docs/image-26.png)

### Repository

- <https://github.com/lfj200411/HDRPVirtualTexture>

### References

- [Virtual texturing write-up by Bing Li](https://zhuanlan.zhihu.com/p/138484024) (Chinese).
- Chen, K. “Adaptive Virtual Texture Rendering in Far Cry 4.” Game Developers Conference, 2015.
- Chen, Ka. “Adaptive Virtual Textures.” *GPU Pro 7: Advanced Rendering Techniques*, p. 131, 2016.

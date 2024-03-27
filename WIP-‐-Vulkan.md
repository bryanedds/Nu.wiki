# The Four Horsemen

Vulkan rendering incorporates four foundational components, here tentatively titled the Four Horsemen:

## Memory Management

Memory management should be relatively simple because little, if any, dynamic allocation is required. Vulkan encourages allocating device memory (VRAM) in bulk, with a limit of at least 4096 allocations available (Sellers, p. 76). Because Nu loads assets on demand in discreet packages, these are the logical units of division. When loading a package, we can determine the total size requirement, allocate a single memory pool, and populate it with the assets as buffers and images. An important consequence of this allocation scheme is that it places a (generous) limit on the number of packages that can be loaded.

## Command System

All of the actual live rendering work is controlled by commands. The infrastructure for processing these commands is the one formidably complex and delicate *system* that must be developed. It is responsible for all of the synchronization, which presents both the major danger of (platform specific) error and the major challenge of optimization. Possible strategies for mitigating or even eliminating synchronization error while facilitating parallel processing should be carefully considered. There is great potential for non-trivial abstraction to this end. We should at least strive toward a layer that completely hides synchronization from drawing instructions, like OpenGL.

## Graphics Pipelines

All of the information needed to tell Vulkan what to draw and how to draw it is hardcoded into static data structures called graphics pipelines. This information includes not only the shaders, but entire multi-pass rendering sequences like deferred rendering. The process of porting Nu's existing rendering architecture will consist of translating it into pipelines. There will be at least three pipelines, one each for 2D, 3D and IMGUI.

## Presentation System

Once the pipelines' output is merged into the final image, presentation is the process of sending it to the screen. These consecutive images are placed in a queue called the swap chain, where they await delivery to an object called the surface, which represents the screen or window via SDL. How the swap chain is set up determines correct synchronization with Nu's framerate, vsync and latency. It is crucial to get this right, but should be simple enough to get out of the way pretty quickly. There should be at least three swap chain images (i.e. places in queue) to prevent delays in writing to the swap chain (Sellers, p. 144).

# Custom Validation

TODO: Learn as we go on this, but let's see what we might be able to anticipate.

# General Notes

* For buffers, and presumably for images, the sharingMode should, for performance reasons, default to VK_SHARING_MODE_EXCLUSIVE (Sellers, p. 44).

* Variables specified in uniform buffers must adhere to memory alignment requirements, see https://vulkan-tutorial.com/Uniform_buffers/Descriptor_pool_and_sets#page_Alignment-requirements.

* Some commentary about validation layers (including a blind spot) at https://vulkan-tutorial.com/Texture_mapping/Combined_image_sampler#page_Updating-the-descriptors.

# References

* Sellers, Graham, *Vulkan Programming Guide: The Official Guide to Learning Vulkan*, Addison-Wesley, 2017.

* https://vulkan-tutorial.com/.
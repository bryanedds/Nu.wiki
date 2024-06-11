# The Four Horsemen

Vulkan rendering incorporates four foundational components, here tentatively titled the Four Horsemen:

## Memory Management

Vulkan provides access to device memory via allocation objects, with an upper limit of at least 4096 such objects (Sellers, p. 76). The number of allocations in use has performance consequences (Sellers, p. 19), so they should be kept as low as reasonably possible. Therefore, it is not appropriate to couple allocation objects with the arbitrary number of packages in which Nu loads assets on demand. They should be stored in, and hence coupled with, the renderer objects, alongside the buffers and images that are bound to them. In theory, the optimal allocation strategy differs between a game in isolation, in which the total number of assets is fixed, and Gaia, in which it can change arbitrarily.

## Command System

All of the actual live rendering work is controlled by commands. The infrastructure for processing these commands is the one formidably complex and delicate *system* that must be developed. It is responsible for all of the synchronization, which presents both the major danger of (platform specific) error and the major challenge of optimization. Possible strategies for mitigating or even eliminating synchronization error while facilitating parallel processing should be carefully considered. There is great potential for non-trivial abstraction to this end. We should at least strive toward a layer that completely hides synchronization from drawing instructions, like OpenGL.

## Graphics Pipelines

All of the information needed to tell Vulkan what to draw and how to draw it is hardcoded into static data structures called graphics pipelines. This information includes not only the shaders, but entire multi-pass rendering sequences like deferred rendering. The process of porting Nu's existing rendering architecture will consist of translating it into pipelines. There will be at least three pipelines, one each for 2D, 3D and IMGUI.

## Presentation System

Once the pipelines' output is merged into the final image, presentation is the process of sending it to the screen. These consecutive images are placed in a queue called the swap chain, where they await delivery to an object called the surface, which represents the screen or window via SDL. How the swap chain is set up determines correct synchronization with Nu's framerate, vsync and latency. It is crucial to get this right, but should be simple enough to get out of the way pretty quickly. There should be at least three swap chain images (i.e. places in queue) to prevent delays in writing to the swap chain (Sellers, p. 144, but cf https://vulkan-tutorial.com/Drawing_a_triangle/Presentation/Swap_chain#page_Creating-the-swap-chain).

# Custom Validation

TODO: Learn as we go on this, but let's see what we might be able to anticipate.

# .Net Binding

Nu's interface to Vulkan is the [Vortice.Vulkan](https://github.com/amerkoleci/Vortice.Vulkan) binding. It is adequately low-level while providing appropriate and very helpful optional abstractions, including selective Vulkan function overloads and most importantly string handling. It also provides invisible cross-platform loading. It is of minimal size and complexity and therefore hackable.

Vortice.Vulkan is partly based on [vk](https://github.com/mellinoe/vk), which is no longer actively maintained. There is also another, more direct, descendent of vk currently under maintenance: [Vulkan.Net](https://github.com/EvergineTeam/Vulkan.NET). It is a beautiful wrapper, but lacks the helpful abstractions.

# Standard

* Common practice and convention for interacting with Vulkan must be adhered to as much as possible. Any deviation may lead to unpredictable results due to inadequate implementation by vendors, aka AMD.

* The claims of validation error messages about user code should be taken seriously and literally. They are very good at revealing deceptive false premises.

* For compatibility, Vulkan code must conform to the latest 1.0.x spec unless and until a required feature forces conformance with a later minor version of Vulkan.

* Vortice.Vulkan's one shortcoming is that it inappropriately uses the Vulkan prefix "vk/Vk" in non-Vulkan functions and types, which is misleading. For clarity, these must be marked "// not Vulkan function" (or equivalent). The regular use types VkString and VkStringArray are excepted.

* If Vortice.Vulkan fails to allow any particular compliance with the spec, this must be noted in a comment. The exception to this is Vortice.Vulkan's internalization of the sType struct member.

## Vulkan functions

* All Vulkan functions must be looked up in the spec upon first use.

* Vortice.Vulkan generally provides two overloads for functions like vkCreateInstance: one accepts a managed pointer (byref) for the handle output and the other requires an unmanaged pointer. For the sake of simplicity, the former should be preferred. No comment required.

* Otherwise, the most conservative overload of Vulkan functions should be the default. i.e. the arguments should normally match the spec.

* Higher-level overloads of Vulkan functions can be used if there is a compelling reason to do so. Use of higher-level overloads and the reason for said use must be explained in a comment.

## Vulkan Structs

* All Vulkan structs must be looked up in the spec upon first use.

* When constructing informational Vulkan structs, only the bare minimal necessary and compulsory members (according *only* to the spec) should be filled out.

## Vulkan Boolean

* Vortice.Vulkan does not enable spec compliant boolean usage. Normal boolean values should be used to provide required type via implicit conversion.

## Pointers

* Pointer handling helpers from Vortice.Vulkan's Interop should be utilized rather than avoided where applicable.

* All arrays and strings must be pinned in memory before unmanaged pointers to them are passed to Vulkan structs or functions.

* Abstractions like VkString must always be used wherever possible for handling unmanaged pointers to strings and arrays.

* Abstractions for handling unmanaged pointers must be assigned with the "use" keyword and named with a standard suffix like "-Wrap".

# General Notes

* For buffers, and presumably for images, the sharingMode should, for performance reasons, default to VK_SHARING_MODE_EXCLUSIVE (Sellers, p. 44).

* Variables specified in uniform buffers must adhere to memory alignment requirements, see https://vulkan-tutorial.com/Uniform_buffers/Descriptor_pool_and_sets#page_Alignment-requirements.

* "The specification document still recommends that you enable validation layers at device level as well for compatibility, which is required by some implementations." (https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Validation_layers#page_What-are-validation-layers) Also, be sure to review this chapter, especially https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Validation_layers#page_Message-callback.

* Some commentary about validation layers (including a blind spot) at https://vulkan-tutorial.com/Texture_mapping/Combined_image_sampler#page_Updating-the-descriptors.

* "The currently available drivers will only allow you to create a small number of queues for each queue family and you don't really need more than one. That's because you can create all of the command buffers on multiple threads and then submit them all at once on the main thread with a single low-overhead call." (https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Logical_device_and_queues#page_Specifying-the-queues-to-be-created) But does OpenGL rely on multiple queues for optimization?

* Pipeline Resource Limits (Sellers, p. 195-6) apparently rendered trivial by descriptor indexing: https://www.youtube.com/watch?v=tXipcoeuNh4.

# References

* Sellers, Graham, *Vulkan Programming Guide: The Official Guide to Learning Vulkan*, Addison-Wesley, 2017.

* https://vulkan-tutorial.com/.

* https://zeux.io/2020/02/27/writing-an-efficient-vulkan-renderer/. Must read article on efficient Vulkan programming.

* https://docs.vulkan.org/guide/latest/index.html. An official source of general info (logistics) about Vulkan.

* https://github.com/KhronosGroup/Vulkan-Loader/blob/main/docs/LoaderInterfaceArchitecture.md. Key source on the Vulkan Loader; also good source on the Vulkan environment generally. This sort of useful discussion extends into https://github.com/KhronosGroup/Vulkan-Loader/blob/main/docs/LoaderApplicationInterface.md.

* https://registry.khronos.org/vulkan/specs/1.3-extensions/html/chap46.html. Contains specification on versioning and compatibility.

* https://vulkan.lunarg.com/doc/sdk/1.3.280.0/windows/getting_started.html. Official documentation on Vulkan SDK; includes an explanation of its versioning.

* https://wiki.libsdl.org/SDL2/SDL_Vulkan_LoadLibrary. Documentation on loading Vulkan from SDL.

* https://source.android.com/docs/core/graphics/implement-vulkan#versions. Official source on Android Vulkan support.

* https://vulkan.gpuinfo.org/displaydevicelimit.php?platform=android&name=maxPerStageDescriptorSampledImages. Data on device texture limits.

* https://community.khronos.org/t/bindless-textures/103941. Useful discussion about how the concept of 'bindless textures' applies to Vulkan.

* https://www.reddit.com/r/vulkan/comments/d4jbss/vulkan_and_c_where_is_it/. Somewhat obnoxious discussion of .Net Vulkan bindings.
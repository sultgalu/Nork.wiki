Welcome to the Nork wiki!

# Deferred Pipeline
Light calculations are usually the most expensive part of rendering a scene. They use complex vector operations and are implemented in the fragment shader, which runs per pixel.

The default way to render Meshes is to use a single shader program, and render the whole object with one draw call. This is called **forward rendering**.
The fragment shader runs on every pixel, and those pixels can be overriden by any of the next draws calls, for example if the next object is in front of the previous one (relative to the camera). In that case the depth test succeeds and the pixel is overriden by the new one.
 
If we have 10 fully opaque objects lined up in front of each other, the worst case scenario is that we draw them starting from the farthest one, and finish with the one that is closest to the camera. The result is that only the closest object is visible, but the light calculations were completed for the other 9 objects as well. You can optimize this by sorting all the obects by how far they are from the camera. The fragments however are only discarded by depth testing after the fragment shader has ran. Which means that the fragment shader still runs for all the objects.

Deferred shading solves this problem by deferring the light calculations to another, single draw call.
It defines two phases (and therefor two shaders):
1. Geometry pass
2. Light pass

## Geometry pass
Every object is goes through the geometry pass, just like in forward rendering. But instead of doing the light calculations, it stores the fragment data that is needed for those calculations (position, normal, diffuse color, specular volume etc..). Where do we store these attributes?

With forward rendering we have a target framebuffer with a color and a depth texture attached. The depth texture stores the fragments depth value for depth testing, and the color texture stores the actual RGB color that is later displayed on the screen.
For a draw call, we can only have one target framebuffer, but we can attach more than one color texture to that framebuffer.
We can create separate textures for position, normal, diffuse, specular data, attach them to a framebuffer, and write to these textures from the fragment shader. We have to attach a depth texture as well, because we still need the depth testing.
These textures together are referred to as the **G-Buffer**.

After all the objects went through the geometry pass, we have all the data in separate textures needed to render the scene with all the visible objects, and do the light calculations.

## Light pass
The light pass shader contains all the complex light calculations from the forward pipelines fragment shader.
The only difference is that it receives the input data differently, it reads them from the g-buffer.

## Disadvantages
With this approach, light calculations are only done for not-discarded, visible fragments, but in the cost of more GPU memory. We need to store those textures somewhere, and the required memory depends on how many textures maps we use, with how many channels, and in what format.
Nork currently uses for the G-Buffers: (byte/pixel)
* position: RGA16F (6 byte)
* diffuse: RGB16F (6 byte)
* normal: RGB16F  (6 byte)
* specular: RG16F  (4 byte)
* depth: R32F  (4 byte)
and for the light pass one extra RGB16F (6 byte) texture.

Altogether this is 32 bytes/pixel.
The forward technique uses only the depth and a RGB16F texture, wich adds up to 10 bytes/pixel.
Overall the deferred shading uses more than 3X more memory, an extra 22 bytes. If our pipeline runs at a 1920x1080 resolution, that is 2,073,600 pixels for a texture, which means roughly 66 MB (66 million bytes) required by the deferred pipeline, 46 MB more than by the forward pipeline (20 MB).
These days 66 MB GPU memory is not that much for an entire pipeline. But the performance benefits are much more apparent.
The more material properties we apply via texture maps, the bigger the memory usage gets.

The real weakness for deferred rendering is that we cannot use some other important techniques with it, such as Blending and MSAA.
But it allows some screen-space rendering techniques, such as screen-space ambient occlusion (SSAO), screen space reflection.

## Conclusion
It is possible, and probably the best option to use both deferred and forward rendering in out pipeline. For example we can render the basic materials (that only have diffuse, specular maps) with deferred, taking its performance advantage. And the more complex ones with forward shading (eg. transparent or reflective objects) being able to use custom shaders with arbitrary texture maps, material properties. 

Our implementation uses only deferred rendering.

# HDR (High-dynamic-range )
In OpenGL we have RGB components clamped between 0 and 1. Pixels with an R component higher than 1 are not displayed brighter.
At first glance this does not seem to be a problem, since we specify our materials diffuse colors in that range as well (usually all RGB channels are stored in bytes, which ranges between 0-255, and when converted to float it is between 0.0f - 1.0f).
But after light calculations, a fragments brightness can actually go above 1.0f. (eg. if it is directly lit by a close point light with great intensity, and maybe even has specular light from the camera angle). But the value is clamped to 1.0f, so even if part of the scene has a brightness of 10.0f, it won't appear brighter than the the other parts having 1.0f brigthness. 

These very bright fragments tend to lose their color too. What originally was a light blue (0.5, 0.5, 1.0) wall, if it is multiplied by 2 because of a strong light (1.0f, 1.0f, 2.0f) the blue component is clamped, and it results in (1.0f, 1.0f, 1.0f) white fragment.

When we allow the fragments to go above 1.0f, we say they are in high-dynamic-range. We already allowed this in our examples, then where is the problem?
The problem is that we have to get these values back to the low-dynamic-range (0.0f - 1.0f), and how OpenGL does it by default is just clamping the values as previously mentioned. That approach did not work well as we saw.

The process of transforming an image from HDR to LDR is called tone-mapping. It is usually one equation, that takes as input an HDR color and outputs the calculated LDR color.
Tone mapping should make very bright and very dark areas more visible.

# Bloom 

Tone mapping allows for displaying a wider range of brigthness on an image, It does this by effectively darkening the image, and allowing the brighter (>1.0) HDR values to fit in the low dynamic range. This means tho that the brightest possible value we can display is still 1.0f, so the very bright fragments will still not look as realistic. 

Bloom solves this by adding very bright areas a glowing effect. This can make scenes a lot more realistic, even tho this is not a physically accurate technique, but just a post-process effect.

Since bloom is a screen-space post-process effect, it takes as input the texture of the rendered scene.
To apply bloom we have to:
* Collect the very bright fragments from the texture
  * we need a target texture to write the separated fragments, we'll refer to it as _bloom texture_
  * set a brightness treshold
  * if a fragment reaches it, write that fragment to the bloom texture 
* Blur the bloom texture. This part is the most important and can be implemented in different ways.
* Add the bloom texture to the input texture (with a simple shader that just adds the fragments together)

## Gaussian blur
Blurring the texture is the most performance expensive part of process.
One way to do it is by applying Gaussian blur to the texture multiple times.
One blur can be implemented by a shader that samples from the texels all neighbours up to N distance in all 2 dimensions. So if N=1, for texel at position x=100,y=100 we would sample from 
| A | 99 | 100 | 101 |
|:----: | :----: |  :----:   |    :----:     |
| 99 | S | S | S |
| 100 | S | X | S |
| 101 | S | S | S |

Where X is the base texel, and S marks the neighbours that we also sample from.
We add all the sampled colors together, than divide by the number of sampled texels ((2N+1)^2), and we have the result color.

All the sampling is done inside a 2 dimensional for loop in the shader. We can see that complexity increases exponentially the higher N we choose, but the quality of the blur also gets better.

## Linear filtering

# Dynamic sky rendering

The most basic way to draw some kind of environment on the scene is using a skybox. It is really useful for giving a static environment. The disadvantage is that it's static, you cannot really play with values such as time of day, weather etc.. .
We can render the actual sky runtime with a shader, which we can parameterize with uniforms, and with that change properties mentioned before.

To do that, we need to understand how the color of the sky depends on.
The atmosphere has particles which scatter light, it actually scatters the smaller wavelengths more. This makes the blue light from the sun scatter away in the atmosphere, only to reach our eyes again from a completely different direction. This is why the sky appears to be blue during the day.
Since the smaller wavelengths scatter away, the bigger ones travel straight onwards. The thicker the atmosphere is, the more blue light scatters away, but red light remains, which makes the sun appear to be reddish. This happens during sunset and sunrise, because the sun is at a very low angle, and its light travels through more atmosphere compared to when it is directly above us.
This is called Rayleigh Scattering. In our calculations when blue light scatters away we call it out-scattering, and when it scatters back into our eyes we call it in-scattering.

The other type is Mie scattering, and it affects all wavelengths equally. This is caused by larger particles such as dust and pollution, and it makes the air look grayish. We talk about in- and out-scattering here as well.

There exist physically accurate formulas to calculate the color of the sky, but they can be expensive to do every frame, and are also quite complex.
We can however write a shader that considers all the in- and out-scatterings, and does not use complex formulas. 
 
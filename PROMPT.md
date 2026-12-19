Build Night City, the neon megacity from Cyberpunk 2077, as a stylized voxel scene that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 20 second video in a wide strip of 1080x360 pixels, placed next to the same scene built by other AI models. Make yours the one people pick.

THE SCENE
- Non-realistic, chunky, colourful voxel style, like a toy diorama made of blocks. Not photoreal.
- It must be instantly recognizable as Night City, not a generic futuristic city. Night City is a dense, rain-slick cyberpunk megacity packed with colossal skyscrapers, gigantic glowing holographic advertisements and billboards, neon signs in hot pink, cyan, yellow and violet, flying cars and AVs gliding between towers, elevated highways, monorail lines, and towering megabuildings.
- Corpo Plaza: the gleaming corporate heart with the immense black Arasaka Tower and its neighbouring megacorp towers, glass and steel facades lit by huge corporate logos and holograms.
- Watson and Little China: crowded streets under tangled neon signage and giant holographic koi and geisha ads, noodle stalls, steam vents, food carts and tiny voxel pedestrians with umbrellas.
- Megabuildings: massive brutalist apartment blocks (H10-style) with stacked floors, glowing windows, rooftop antennas and landing pads.
- Japantown and the Kabuki markets: red lanterns mixed with neon, arched gates, cherry-pink holograms, and stacked market stalls.
- The skyline should also show Pacifica's half-built ruins and the distant edge of the dusty Badlands, with Night City's famous hazy orange-purple night sky.
- The scene has distinct, readable areas the camera will fly through: the whole skyline, Corpo Plaza and Arasaka Tower, the neon streets of Watson and Japantown, the megabuildings, and the hero skyline at night.

TIMING AND CAMERA
- 0 to 11.5 s: the whole Night City skyline, Corpo Plaza, megabuildings and neon districts are in frame, the camera orbits slowly over the city. Building is already going on at 0 s.
- 11.5 to 15 s: the camera swoops down from the skyline toward the neon streets, past giant holograms and flying cars.
- 15 to 20 s: glide at evening-to-night street level through the rain-slick neon streets toward the landmark Arasaka Tower in Corpo Plaza, ending on a hero view of the glowing tower and skyline with holograms, neon reflections on wet streets and flying cars overhead.

TECHNICAL RULES
- The page fills the window. Draw only the scene and the HUD: no titles, buttons or captions.
- Show a HUD in the top left of the scene with YEAR / PEOPLE / BUILDINGS and a fourth stat that fits the scene.
- Keep the top right corner (460x80 px) and the bottom left corner (420x120 px) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 20. It sets the whole scene (construction, holograms, neon flicker, rain, flying cars, traffic, pedestrians, camera, particles, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 4 8 11.5 15 17.5 19.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures, fix what is broken, ugly, hard to see, unrecognizable or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the scene. Make it as detailed, colourful and polished as you can.

Your scene will look different from mine. Each run gives a new result.

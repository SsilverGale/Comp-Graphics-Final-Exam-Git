**#1 Water Graph**

<img width="1852" height="917" alt="image" src="https://github.com/user-attachments/assets/d051ffad-f9c3-4703-ae93-650f9f17e311" />

Probably the most simplictic of my shaders, this can be broken down into 2 parts. First we have the vertex shader that moves the water up and down. 
We take out the y compeneted in order to add noise so that the water does not move uniformily. On to of that, I also add scrolling to said noise in order
to make it look like the water is shifting. Then for the fragment part of this I just went super simple and added a tiling textur that scrolls.

**#2 Hologram/Fire**

<img width="1721" height="912" alt="image" src="https://github.com/user-attachments/assets/137d26e3-4527-40a7-855a-d587e9fbd2e4" />

Finding a way to fit a hologram effect into this scene was a little awkward but I ended up adding it to the fireball. The fireballs is made up of 3 main components.

First off we got the Lines moving. I decided to use triplanar mapping for this because it let's me skip setting up UVs. On top of that it makes mores sense for 
the lines to follow worl space instead of UVs when it comes to a hologram. I also only used the r value of the position so the lines would only move and render on the 
X-axis.


Then we got the specular. I added this because it looked like there was specular on the fireball in the reference image. The technique I used is pretty much the same one
we learnt in class.

Finally we have our rimlight so that the hologram has an outline. Fresnel effect is the fastest way to acheive this so that's what I did.

We have our finall little spagetti sections which is basically just combining all the colors and alphas in order to give us our final look

**#3 Custom Lighting**

<img width="1335" height="842" alt="image" src="https://github.com/user-attachments/assets/edd23f13-1988-4260-a988-9d4a0ed3e103" />

For my shader from the 1st semester, I chose to go with a custom lighting shader. Partially because I wanted to redeem myself from the midterm.
This shader takes in diffuse, ambient, specular, and rim lighting.

The diffuse is simple, just dot product of main light direction and normal vector

The ambient is a repeat of the diffuse but with a minus 1 node and a multplier for power

The specular and rim lighting are the same as the hologram

This shader is applied to the tank and bridge

<img width="512" height="512" alt="Lighting Diagram" src="https://github.com/user-attachments/assets/ee31e360-4007-4af7-a4ac-1a4b5997d6d4" />

**#4 Toon shader**

<img width="1632" height="752" alt="image" src="https://github.com/user-attachments/assets/8b63c6ab-c245-4488-ac00-ccd783deeb26" />

For my shader from this semster I chose a toon shader that was applied to the player.

My method of remapping and then addition of the outline were the main differences from how we did things in class.

The outline/rimlight is the most interesting part of this as it uses the rimlight in a way that feels natural for toon shading. This is because the step
node gives us that hard edge that is a core part of the toon shader aestetic.

The remapping works because adding 1 makes sure that nothing is at 0, and then dividing my 2 smooths things out.

**Final Notes:**

All model and textures were made by me during exam time


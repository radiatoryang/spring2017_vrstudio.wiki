These are VR usability / design guidelines for avoiding simulation sickness for most users. Obviously if you want to do something experimental or risky, feel free to ignore these guidelines. These are based on a lot of accumulated research in VR over the past few years. Mike Alger's research has been super helpful, see ["VR Interface Design Pre-Visualisation Methods"](https://www.youtube.com/watch?v=id86HeV-Vb8)

# NEVERs:

### Never interrupt motion tracking
Most plugins won't even let you do this directly anymore... don't hack around it, either

### Never "reasonably" accelerate / smooth player movement

Acceleration is the rate of change of velocity. Changes in acceleration are supposed to trigger our proprioception. (e.g. you really feel when a plane take-offs and lands, but not when it cruises at constant speed... on a moving train, you don't feel like you're moving at all, and you rely more on visual monocular cues to understand relative motion)

if you must move the user, either (a) accelerate to full speed instanteously and brake instaneously, or (b) teleport. There's also theories that slow acceleration with slow top speeds can be OK

This is very different from video game feel, where we often ease in / ease out, or smooth movements a lot... in VR, never smooth the player's movement

### Never move the camera without permission / no screenshake (!!!)
Anything that "changes the horizon" is bad, stuff like jumping / flying / rolling... 

### Never use screenshake
No, seriously

### Never use the Unity FPS Controller / make users rely on keyboard or mouse... no WASD
It's bad for VR, just code your own, it's OK. The keyboard is really bad because HMDs are blindfolds, we cannot see the physical keyboard anymore. I hope this is obvious!

***

# AVOIDs

### Avoid putting things behind the user or directly above the user
People never look behind or above themselves, and it's hard to get their attention / make them do that

### Avoid screen overlays and UI
Don't parent things to the camera, and don't overlay text or HUD onto the screen. The only exception is maybe a crosshair or aiming reticule in the middle of your screen.

### Avoid text
VR displays are going to be low resolution for a while. Avoid small text or a lot of text. If you need text, make sure it's big with sensible column widths -- or make the text element enlarge dynamically if the user looks at it / hovers over it

### Avoid putting interactive stuff < 0.5m from the user, or > 20m
To focus on very close objects, you basically have to cross your eyes... far objects lose stereo separation / depth perception

***

![](https://dl.dropboxusercontent.com/u/19887116/pics/alger_fov.gif)

# SHOULDs

### Should: embrace intangibility
- let objects penetrate / go through each other, let the user stick their head / hands INSIDE things as interactions
- a ghost or "hologram" metaphor can help you communicate "put your controller inside this controller-shaped hologram, and match the hologram's rotation, and it will trigger ____"
- an "eating" metaphor involves picking things up and cramming into your face in VR, and it's pretty fun
- VR users are good at knowing when and when NOT to stick heads or hands into things. They will often duck their head for low clearance, avoid virtual walls, etc. Don't worry about this too much

### Should: distribute your UI throughout the world
- the most comfortable UI is ~1.3 meters in front of user, 15-50 degrees below eye level (looking down is easier than looking up)
- 100 degree arc in front of user = easy to see
- 150 degree arc in front of user = comfortable head turning movement
- 200 degree arc in front of user = have to strain neck a little bit, OK for short times
- outside of 200 degree arc = have to really turn body to see, uncomfortable

### Should: make your UI dynamically contextual / situational
if a UI element isn't important at the current time or current context, then hide it... in general, use proximity and measure distance between objects... hide distant elements so you don't clutter the world. In Unity, use Vector3.Distance() to easily measure the distance between two points.

### Should: UI interface raycasts (gaze, laser pointers) should fire in "cones" so that the raycast gets "thicker" in the distance
In Unity, you can use Vector3.Angle() to measure the degrees between two directions, and then use a Raycast or Spherecast to confirm a line of sight

### Should: if moving the camera, have some kind of "cockpit"
"Cockpit" could be the pilot's cabin of a plane or spaceship, or maybe the interior of a car or boat, or even something figurative like a body (see "body awareness" in games). There's even research around virtual noses!... The idea is that these bits of "visual" stuff stay static / unmoving, which helps your body process VR movement and not expect acceleration

### Should: if moving camera quickly and/or turning a player vehicle, then occlude peripheral vision
see Google Earth or Eagle Flight... the idea is that your peripheral vision field changes a lot when you move or rotate, and if we blur / obscure / occlude it, then you won't consciously notice AND it'll help you be less sick

### Should: use haptics / vibration
Rift and Vive controllers have good fine-grained haptics motors, and human hands are pretty sensitive... use small pulses to indicate triggers / hovers / continuous interactions
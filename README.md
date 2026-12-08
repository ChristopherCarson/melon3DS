<p align="center"><img src="res/readme-logo.png" alt="melonDS logo" width="256"></p>
<h2 align="center"><b>melon3DS</b></h2>
<p align="center">

An AI coded fork of MelonDS that renders DS games in proper Geometry 3D.

This is experimental and was created primarily to play Phantom Hourglass and Spirit Tracks in glorious 3D as if they were native 3DS games.
<hr>

### Technical 3D demo

[![melon3DS 3D technical demo](https://img.youtube.com/vi/-V0UiKrIEco/hqdefault.jpg)](https://youtu.be/-V0UiKrIEco)

### Stereoscopic screens

In Config > Video settings, select OpenGL (Classic) or OpenGL (Compute shader) and enable
Stereoscopic bottom screen, Stereoscopic top screen, or both. Compute can avoid shadow
flickering seen with Classic.
Adjust Stereo separation to control the depth effect. Separation is 50% stronger than in
the initial stereo build, including for previously saved settings.

Optionally enable Adaptive stereo strength to reduce separation in scenes with large
estimated eye disparity. Stereo separation remains the maximum strength; Depth target
sets the approximate disparity target in native DS pixels. Lower targets reduce the
effect more aggressively. This scene-based estimate is not a strict limit or a direct
camera-zoom detector, so adjust it for the game. It responds to small foreground
objects while ignoring tiny outliers; strength returns gradually as the scene changes.

Screen-filling translucent mist/fade polygons with constant depth and vertices on
the screen boundary are treated as flat overlays. They do not reduce adaptive
strength, move convergence, or widen automatic edge cropping. This prevents
screen-space mist (such as on Phantom Hourglass's Ghost Ship) from flattening the
world behind it. This is a geometry heuristic, not a general fog detector;
ordinary depth-based hardware fog and world-space translucent geometry are unchanged.

Keep 2D in front of 3D (on by default) helps when the camera moves close, such as
zoomed-in dialogue. The game's flat 2D elements, like text boxes and the HUD, sit at
the screen plane, so close-up 3D would otherwise appear in front of them. This option
pushes the whole 3D scene back just far enough that the nearest large 3D objects sit
at the screen plane, then eases back as the camera pulls away. Scenes that stay behind
the screen are unchanged. Use it together with Adaptive stereo strength, which accounts
for the extra depth when reducing separation; without it, distant scenery can end up
with large disparity during close-ups.

The stereo shift leaves thin columns without scene content at the side edges of each
eye view, which can show the backdrop color or artifacts. Raise Stereo edge crop in
Video settings to black out that many native DS pixel columns on both the left and
right edges of every eye view; use the smallest value that hides them. The default
of 0 disables manual cropping. Optional Automatic stereo edge crop estimates the
necessary width from 3D geometry at the screen edges. It changes only after every
frame for the Auto crop settle frames setting (30 frames, about half a second, by
default) calls for a wider, or narrower, crop, so camera transitions and widths that
keep bouncing do not move the bars. Raise the setting for steadier bars, or lower it
for faster reactions. Changes then
ease in over a few frames. The manual crop remains the minimum, and the automatic estimate is capped
at 64 native pixels per edge. It is not exact: geometry already clipped by the DS
cannot always be detected, and the black bars also cover 2D content near the edges.

Optional Fit 2D graphics inside stereo crop squeezes the displayed 2D layers between
the bars, helping keep edge HUD elements visible. It follows the current crop and
holds the last crop width when no stereo 3D scene is displayed, so full-screen 2D
maps and menus do not widen after a screen swap. Automatic adjustment resumes when
stereo 3D returns. It does not change display capture or the stereo 3D view; when a
game shows 3D on both screens and the emulator uses its flat fallback, that flat 3D is
squeezed with the alternating captured image to prevent flicker.
Other 2D graphics are also squeezed,
including captured images shown as 2D. Touch input follows the squeezed 2D image;
touch targets based on the unchanged 3D scene may be misaligned.

When only bottom stereo is enabled, the top screen appears once above the two bottom
views. To separate the screens, open another window with View > Open new window, then
use View > Screen sizing to set one window to Top only and the other to Bottom only.
Both bottom views accept touch input.
While a stereo layout is shown with the OpenGL display, melonDS replaces the system
mouse pointer with a green cursor drawn at the same position in both eyes, so it
appears at screen depth like the 2D UI. Outside the eye views it is drawn once. Over
flat screens and the rest of the game view, the same green cursor is used as a normal
pointer. In Video settings, disable 3D mouse cursor to restore the normal system
pointer. Mouse cursor color opens a color picker that
changes the pointer in both flat and stereo views. The default remains green.
Hide mouse after inactivity applies to both.
For a display that expands half side-by-side 3D, enable Half SBS in Video settings;
each eye is squeezed horizontally so the display can expand it to the correct shape.
Enable Stereoscopic top screen to show the top screen as a side-by-side pair,
including in a Top only window. The top pair has depth when the game directs 3D
geometry to that screen; 2D content appears identically in both eyes.
Keyboard and joystick shortcuts for toggling each screen's SBS 3D can be assigned
under Config > Input and hotkeys > General hotkeys. Each shortcut operates independently.

Games that show 3D on both screens (for example Phantom Hourglass's title screen) render
one scene per frame and display the other from a display capture. With Stereo for
dual-screen 3D (per-eye capture) enabled (the default), melonDS keeps a left and right copy
of each capture, so both screens stay stereoscopic. This uses additional graphics memory
(roughly 2x the capture buffers) and renders every eye view while a game uses display
capture. Captures drawn through sprites remain flat. If a game misbehaves, disable the
option: the renderer then detects
rapid screen swaps near display capture as a sign of dual-screen 3D and temporarily uses
the same flat image for both eyes to reduce stereo ghosting. This heuristic may not
recognize every game. Stereo returns shortly after swapping stops. With per-eye capture,
automatic stereo edge crop covers the wider of the two alternating scenes, and the
captured copy of each scene keeps the same crop and 2D inset as its live view.

With both screens stereoscopic and per-eye capture enabled, the experimental
"Skip center 3D in dual-screen scenes" option substitutes the left-eye 3D view for
the center view while dual-screen 3D is detected. It can reduce rendering work,
but normal captures and emulated VRAM may then contain a shifted image, potentially
causing visual glitches or changing game behavior. It is off by default; disable it
if a game misbehaves. Detection can lag scene transitions.
The regular OpenGL renderer also requires image-copy support for this optimization;
otherwise it continues to render the center view.

Stereo renders two views of directly displayed 3D geometry. 2D layers remain flat,
as do display captures without per-eye capture. Geometry clipped by the original DS view can be
missing at the edges, especially with larger separation. Stereo layouts override rotation
and screen swapping. Without the top-screen option, a display that splits the whole
picture will also split the single top screen unless it is shown in a separate window.
Stereo renders only the 3D views that are on screen: two eye passes while the 3D
engine is on a stereo screen, or one normal pass when it is on the other screen. Games
that use display capture, or that just swapped screens, briefly render all three passes
(except when experimental center-view substitution is active),
which can be substantially slower, particularly at high internal resolutions. Enabling
the top pair also uses additional graphics memory.

Both OpenGL renderers share a streamlined 2D compositor that selects the top two
visible layers in one background pass and reuses scanline/configuration uploads across
stereo views. Layer priority, blending and emulated scanline timing are unchanged.

With OpenGL (Compute shader), Video settings also offers an optional upscaling filter for
pixel art: the Android-style HQ4x, or xBRZ, which keeps edges sharper. It smooths the
displayed image without reducing the internal rendering resolution. By default
("Upscaling filter: 2D graphics only") it is applied only to 2D graphics such as
backgrounds, sprites and text, keeping 3D models sharp; uncheck that option to filter the
complete image, including 3D. It replaces the regular screen filtering while enabled and
does not affect DS display capture. It can reduce performance, xBRZ more so than HQ4x.

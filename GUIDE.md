# KeyCam SDK for Windows: guide

`keycam.dll` with a plain C API, 64-bit. No browser and no web view: pictures go in, pictures come out, or it draws into your window. Every function is described in `include/keycam.h` and `include/keycam_ai.h`.

## The package

| Folder | What |
|---|---|
| `bin` | `keycam.dll` and the DLLs it needs. Copy all of them next to your program. They need nothing but Windows itself, no redistributable |
| `lib`, `include` | `keycam.lib` and the headers, for Visual Studio 2022. MinGW links with `keycam.dll` directly |
| `models` | AI background, face models, and `keycam_items.kci` with the 3D items |
| `licenses` | The licenses of the parts by others. Pass them on with your program |

`onnxruntime.dll` and `DirectML.dll` are only for AI and faces. `libEGL.dll`, `libGLESv2.dll` and `d3dcompiler_47.dll` are always needed; do not swap them for those of Chrome, Edge or Electron.

## In C or C++

```c
#include <keycam_ai.h>              // brings keycam.h

char error[1024];
kc_context *gl = kc_context_create(window, error, sizeof error);      // or your own OpenGL ES 3 context
kc_engine *cam = gl ? kc_create(error, sizeof error) : NULL;          // everything stays on this thread
if (!cam) return fail(error);

kc_net find = {0}, points = {0};                                      // the two face models, from memory
find.struct_size = points.struct_size = sizeof(kc_net);
kc_model_file f = {0};
f.struct_size = sizeof f, f.data = detection, f.size = detection_size, f.device = KC_AUTO;
kc_net_open(&f, &find, NULL, error, sizeof error);
f.data = landmark, f.size = landmark_size;
kc_net_open(&f, &points, NULL, error, sizeof error);
kc_set_face_nets(cam, &find, &points);                                // the engine owns them now
kc_set_items(cam, items, items_size);                                 // keycam_items.kci

kc_look *look;
if (kc_look_open(file, file_size, &look, error, sizeof error) == KC_OK) { kc_set_look(cam, look); kc_look_release(look); }

// for every camera picture
kc_frame in = {0};
in.struct_size = sizeof in, in.source = KC_BGRA, in.width = 1280, in.height = 720, in.pixels = picture, in.time_ns = now;
if (kc_process(cam, &in) != KC_OK) log(kc_last_error(cam));
kc_output out = {0};
out.struct_size = sizeof out, out.width = window_width, out.height = window_height, out.mirror = 1;
kc_draw(cam, &out);
kc_context_swap(gl, 0);
```

A new engine shows the camera as it is (`mode` 0). `kc_auto_green_screen` or `kc_set(cam, "mode", 1)` starts the green screen.

## What do I call for ...

| I want | Call |
|---|---|
| the person over my own video | `view = 3` in `kc_read` or `kc_output`, see below |
| pictures back without slowing down the graphics card | `kc_read_start`, `kc_read_take` |
| to know which camera picture I got | `id` and `time_ns` of `kc_frame`; they come back in `kc_read_info` and `kc_state` |
| faces without any effect | `kc_set(e, "track_faces", 1)`, then `kc_faces` and `kc_face_get`: number, box, points, head turn, 52 expressions |
| more than one face | `kc_set(e, "people", 3)` |
| only the outline of the person | `view = 1` |
| the green screen set up by itself, and the values it found | `kc_auto_green_screen`, then `kc_get(e, "tolerance", &v)`, `kc_get_color(e, "key", &rgb)` |
| a green shirt in front of a green screen | `kc_set_model` and `keep_clothes` (on by default) |
| to give the camera picture as it comes, without converting | `source = KC_NV12`, see below |
| a camera that lies on its side | `rotate` of `kc_frame`: 90, 180 or 270 degrees clockwise |
| only a part of the picture | point `pixels` at its first pixel and give the stride of the whole picture; nothing is copied |
| to go on after the graphics card was reset | `kc_recover` when a call says `KC_GRAPHICS_LOST` |
| another size than the camera has | any `width` and `height` in `kc_read` or `kc_output`; `max_width` limits the size the engine works at |
| to know why nothing is shown | `kc_state`: `person`, `missing`; `kc_last_error` |
| to know what a look file needs and this version cannot do | `kc_look_skipped` |
| every option with its range | the comments in `keycam.h`, and the table below for those of a look |

## Options of a look

Set them one by one, or all at once with a `.kclook` file made in the KeyCam app. Switches are 0 or 1. Words go through `kc_set_word`, colours through `kc_set_color`.

| Option | Values |
|---|---|
| `beauty.` `smooth` `spots` `tone` `underEyes` `teeth` | 0 to 1 |
| `look.` `brightness` `warmth` `saturation` | -1 to 1 |
| `look.contrast` | -0.4 to 0.6 |
| `look.filter`, `look.amount` | `none` `warm` `cool` `vivid` `cinema` `vintage` `bw` `neon`; 0 to 1 |
| `makeup.` `lips` `blush` `eyeshadow` | switch, with `lipColor` `blushColor` `eyeshadowColor` and `lipStrength` (0 to 1) `blushStrength` `eyeshadowStrength` (0 to 0.8) |
| `makeup.eyeliner` | 0 to 1 |
| `reshape.` `head` `forehead` `eyes` `eyeSpacing` `noseWidth` `noseSize` `noseLength` `lips` `smile` `chin` `chinWidth` `jaw` `vShape` `width` `cheekbones` | -1 to 1 |
| `reshape.enabled`, `reshape.amount` | switch; 0 to 2, for all of them together |
| `wear.glasses` | `none` `round` `aviator` `heart` `nerd` |
| `wear.hat` | `none` `cap` `crown` `party` `santa` `ears` `bunny` `horns` |
| `wear.earrings` | `none` `hoop` `drop` `pearl` |
| `wear.mask` | `none` `medical` `masquerade` `hero` `skull` `cyborg` `tiger` |
| `wear.mustache`, `wear.beard` | `none` `handlebar` `chevron` `pencil`; `none` `full` `goatee` `stubble` |
| `wear.matchBrows`, `wear.beardColor` | switch: colour of the brows; colour, used when it is off |
| `wear.tattoos` | list with commas: `tribal` `roses` `stars` `teardrop` `gamer` `warpaint` |
| `wear.head` | `none` `person` `fox` `cat` `panda` `robot` `pumpkin` `astronaut` |
| `wear.headHair` (person) | `short` `fade` `long` `ponytail` `curly` `bun` `hijab` `bald` |
| `wear.headOwnColors` | switch, with the colours `headColor` `headColor2` `headEyes` `headCloth` |
| `react.` `mouth` `smile` `blink` | `none` `hearts` `confetti` `stars` `bubbles`; `mouth` also `fire` |

## The person over your own video

```c
kc_set(cam, "mode", 1);                                    // or 2: AI, without a green screen
kc_read want = {0};
want.struct_size = sizeof want, want.format = KC_BGRA, want.width = 1280, want.height = 720, want.view = 3;
kc_read_info info = {0};
info.struct_size = sizeof info;

// for every camera picture
kc_process(cam, &in);
kc_read_start(cam, &want);                                 // KC_BUSY: 4 are on the way, take one first
if (kc_read_take(cam, person, size, 0, 0, &info) == KC_OK) // usually the picture before; info.id and info.time_ns say which one
  put_over(video, person);                                 // video = person + video * (255 - alpha) / 255
```

The colours are multiplied with alpha already, as `QImage::Format_ARGB32_Premultiplied`, Direct2D and most mixers want it. In OpenCV that is a `CV_8UC4`. Mix in whole numbers, not in `float`: at Full HD that is about ten times faster. Better still, draw both with the graphics card.

`view = 3` works in `kc_draw`, too, if you have an OpenGL ES context of your own. The background options do nothing in it, and filters and colour tables colour the person only, not your video. Glowing effects are laid over it, not added to it.

Is your program done with the picture faster than the graphics card, `kc_read_take` says `KC_NOT_READY`: show the last one again. Never wait for it in the thread of the camera.

Measured with a Full HD output from a 1280x720 camera picture, green screen, Radeon RX 9070 XT, time of the calling thread per picture:

| | `kc_read_rgba` | `kc_read_start` and `_take` |
|---|---|---|
| cut-out | 3.0 ms, slowest 4.2 | 1.9 ms, slowest 3.0 |
| with a hat, earrings and stickers | 4.7 ms, slowest 6.1 | 3.0 ms, slowest 4.1 |

## The camera picture as it comes

```c
in.source = KC_NV12, in.width = 608, in.height = 1080;           // an upright part of a 1920x1080 picture
in.pixels    = y  + top * stride + left;                         // left and top: even numbers
in.pixels_uv = uv + top / 2 * stride + left;
in.stride_bytes = in.stride_uv_bytes = stride;
in.yuv = KC_BT709;                                               // small cameras: KC_BT601
in.id  = number;                                                 // comes back with the result
```

Most cameras and video decoders give NV12. The graphics card does the conversion, and only for the part you use. `rotate` turns pictures in memory; `width` and `height` are then those of the picture as it lies there. Turn a camera by 90 degrees for upright videos rather than cutting a strip out of a wide picture: that gives three times as many pixels.

**Following the person.** The part may move from picture to picture. Measured on two people with a part that moves by up to 16 points per picture: the outline stays the same (0.5 of 255 on average, with green screen and with AI). Hats and glasses tremble by a few points in fast moves; if that shows, keep the part still and move the finished cut-out instead. Lay the cut-out where its own picture was: with `delay` 1 and with `kc_read_take` it is not the newest one, `kc_read_info.id` says which.

## When the graphics card is reset

That happens when a driver crashes or is updated, or a laptop changes its graphics card. Every call then says `KC_GRAPHICS_LOST` at once, nothing hangs.

```c
if (r == KC_GRAPHICS_LOST && kc_recover(cam, gl) != KC_OK) try_again_in_half_a_second();
```

Options, look, colour table, items, models and the numbers of the faces are as before; set a background picture again. AI models start anew by themselves, which takes about half a second once. If you have a context of your own, make a new one first and call `kc_recover(cam, NULL)`. Tested by taking the devices away while everything runs, not yet with a real driver crash.

## Threads

One thread for everything that takes a `kc_engine` or `kc_context`. Other threads may open files and models meanwhile: `kc_look_open`, `kc_model_open`, `kc_net_open`, `kc_ai_choose` and the others that the header names. The engine has its own threads for the AI. In a program with a user interface, give the engine a thread of its own and hand over only the newest picture; do not let the camera, the video and the recording wait for each other.

## Versions

`kc_version` is 0.3.1. Structs only grow at their end and the library takes the shorter ones of older headers, so an app built with 0.1 or 0.2 runs with 0.3 without a new build. Options and functions are not taken away or changed within 0.x; what is planned to go is marked in the header one version before. One exception so far: 0.1 accepted `react.hand` and did nothing, since 0.2 it is refused.

## AI background

`keycam_ai.h` opens model files and `kc_ai_choose` picks between them; `kc_set_model` in `keycam.h` also takes a model of your own.

| Level | Models | For |
|---|---|---|
| best | MODNet for the edges, guided by Longpipe medium | graphics cards, strong phones |
| balanced | Longpipe medium, 512x320 | most phones |
| fast | Longpipe small, 384x224 | weak phones, processor only |

Measured on pictures with a known outline and on 160 photos of real people (COCO; Longpipe was also trained on COCO pictures, so its photo score may be flattering):

| | Edge error | Photos, overlap |
|---|---|---|
| MODNet alone | 8.0 % | 0.71 |
| Longpipe medium | 14.8 % | 0.83 |
| both together | 9.2 % | 0.81 |

Every picture is shown with the outline made from that same picture, so nothing of the room trails behind a moving person. With `delay` 1 (standard) it comes one picture later. Nothing of the camera is shown before the first outline, when a model fails, or when it hangs (more than 2 seconds).

Files, in `models`: `modnet_half.onnx`, `lp_medium_*.onnx`, `lp_small_*.onnx`. The MODNet file leaves its size open: set `width` 512 and `height` 288 in `kc_model_file`, for upright pictures 288 and 512.

## Clothes in the colour of the screen

By colour alone a green shirt is green screen. When a model is set (`kc_set_model`), it has a look now and then while mode 1 runs, without anybody waiting for it. If a part of the person would vanish, its outline is used from then on, only beside places that have the colour of the screen. All other edges still come from the colour. Costs nothing while the clothes are another colour. `keep_clothes` 0 switches it off. A shirt in exactly the same green works too, but a gap between arm and body may then stay green.

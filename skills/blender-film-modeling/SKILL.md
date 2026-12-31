---
name: "blender-film-modeling"
description: Use to build a 3D model, realistic picture or movie shot in Blender with Python: whole animals with ears, eyes, legs and feet, hair, water, light, lens, render, GLB. film-quality-render judges the look.
---

# Blender film modeling

Ten steps from an empty file to a picture or a movie shot that looks filmed, with a tested Python kit. The kit gives a good start. The last half of the quality comes from anatomy, references and review rounds.

If the film-quality-render skill is there, load it as well: it says what each kind of surface needs and how to review.

## Before you start

1. Ask for or decide: the subject, picture or shot, what it's for, and any reference photos.
2. Find Blender: `blender --version`, then run scripts with `blender -b -P script.py`. Without it, `pip install bpy` works when the Python version matches the one that release needs. Ask before installing on the user's computer.
3. If the folder holds GIFs named Step_01 to Step_10, extract several frames of each and look at them. They show this method on a pelican. Follow the method and don't copy the pelican.
4. Use your own models or free material whose licence allows it. No logos and no known characters. Never sign up for or pay for anything.
5. Finish one subject before starting a second.

## The ten steps

Show the user a picture after steps 2, 3, 6 and 9.

1. **Plan the shot.** Write one paragraph: what the subject does, lens in mm, distance, focus point, direction of the main light, what is blurred in front and behind, and the one thing to notice.
2. **Build the body.** List the real parts with sizes as a share of body length. Fuse the large forms into one body, add the small parts (eyes, claws, wings) separately, and break the symmetry. Go through the parts list below and tick off every part, down to ears and claws. A missing or hidden part is a fault, not a detail. Render in plain gray from three sides and correct the shape now, because hair and color never save a wrong shape. Joints: two bones and a foot target per leg, so the feet stay while the body moves.
3. **Grow the surface.** Real hair, feathers or scales, never a painted picture of them. Start with 3% of the hair to check the body under it, then go to 50,000 to 150,000 for a close-up. Shorter and thinner on face and legs. Short and flat reads as feathers, long and clumped reads as fur.
4. **Trace the rays.** Draft at 960 wide with 16 to 32 samples. Final at 128 or more. If the denoiser smears hair, raise the samples.
5. **Let light through.** Wings, petals, ears, fins and leaves use the thin material, with a light behind them. Very bright, saturated color there looks like plastic: use weak colors, veins and uneven edges, and let real thickness vary.
6. **Look through a lens.** 70 to 100 mm and f/2.8 to f/5.6 for animals up close, focus on the eye, something soft in front and behind, 180-degree shutter.
7. **Water, if there is any.** One moving surface makes everything: bend, reflections, light net and light shafts. Under water, fade each color by distance inside the materials, red first. Adding haze afterwards from depth gives bands. A crowded background and good haze do more than one perfect fish.
8. **Film finish.** AgX view, faint glow on highlights, slight softness, gentle color balance, then fine grain. Small amounts.
9. **Review.** Give only the pictures to a reviewer with a fresh context. Fix the two worst faults that more than one reviewer names, render again, use a new reviewer. Up to five rounds. Also show it blind beside the user's own reference and ask which looks more real.
10. **Final picture or shot.** For movement: small preview first, frames saved one by one as PNG so that the render can resume, neighbouring frames checked for jumps, then joined with ffmpeg.

## Every part has to be there

Write this list for your subject before modelling, then check it on a gray picture and again on the final one. Name any part you leave out and why.

| Subject | Parts people miss |
|---|---|
| Furry animal | ear cups with a thin rim and hair at the base, eyes with lids and a wet cornea, nose with nostrils, mouth line, whiskers, elbows and knees, wrists, paws with separate toes, pads, claws, tail |
| Bird | bill in two halves with nostrils, bare skin and lids round the eye, ear covers, shoulder and flight feathers in rows, tail feathers, scaly legs, toes with claws or webs |
| Fish | gill covers, mouth with lips, nostrils, eye without lids, side line, two pairs of fins and the single ones with rays, tail fin |
| Insect | feelers with segments, compound eyes, mouth parts, three pairs of legs with segments and hooks, wing veins and hinges, body plates |
| Person | hardest of all: use backs, silhouette, distance or gloves |

Order: large body and legs first and fused into one skin, then eyes placed on that skin, then hair with bare places round eyes, nose and feet, then ears, whiskers, nose, claws and tail. Place eyes and whiskers with `on_skin`, because a guessed position ends up inside the head.

## The kit

Save as `film_kit.py`. Tested with Blender 5.3.1 on a computer without a graphics card: a mouse with 83,000 hairs at 960 x 540 and 32 samples took about a minute. In another version, run the small example first and correct any name that changed.

```python
import bpy, time
import numpy as np
from mathutils import Vector

def new_scene(width=1280, height=720, fps=24):
    bpy.ops.wm.read_factory_settings(use_empty=True)
    s = bpy.context.scene
    s.render.engine = "CYCLES"
    s.render.resolution_x, s.render.resolution_y, s.render.fps = width, height, fps
    s.world = bpy.data.worlds.new("World")
    return s

def pick_device():
    """Use the graphics card that is really there. Returns the name to report."""
    s = bpy.context.scene
    try:
        prefs = bpy.context.preferences.addons["cycles"].preferences
        for kind in ("OPTIX", "CUDA", "HIP", "METAL", "ONEAPI"):
            try:
                prefs.compute_device_type = kind
            except TypeError:
                continue
            prefs.refresh_devices()
            cards = [d for d in prefs.devices if d.type == kind]
            if cards:
                for d in prefs.devices:
                    d.use = d.type == kind
                s.cycles.device = "GPU"
                return f"{kind}: {cards[0].name}"
    except KeyError:
        pass
    s.cycles.device = "CPU"
    return "CPU"

def film_settings(samples=128, blur=True):
    s = bpy.context.scene
    c = s.cycles
    c.samples, c.use_adaptive_sampling, c.adaptive_threshold = samples, True, 0.02
    c.use_denoising, c.denoiser = True, "OPENIMAGEDENOISE"
    c.denoising_input_passes = "RGB_ALBEDO_NORMAL"
    c.max_bounces, c.transmission_bounces, c.transparent_max_bounces = 12, 12, 16
    s.render.use_motion_blur, s.render.motion_blur_shutter = blur, 0.5  # 0.5 = 180 degrees
    s.view_settings.view_transform = "AgX"
    s.view_settings.look = "AgX - Medium High Contrast"

def skin_mat(name, color, rough=0.45, scatter=0.15, scale=8.0):
    """Color and bumps vary at two sizes, and light scatters inside."""
    m = bpy.data.materials.new(name)
    m.use_nodes = True
    n, l = m.node_tree.nodes, m.node_tree.links
    b = next(x for x in n if x.type == "BSDF_PRINCIPLED")
    big, small = n.new("ShaderNodeTexNoise"), n.new("ShaderNodeTexNoise")
    big.inputs["Scale"].default_value, small.inputs["Scale"].default_value = scale, scale * 14
    ramp, bump = n.new("ShaderNodeValToRGB"), n.new("ShaderNodeBump")
    dark = [x * 0.55 for x in color]
    ramp.color_ramp.elements[0].color = (*dark, 1)
    ramp.color_ramp.elements[1].color = (*color, 1)
    bump.inputs["Strength"].default_value = 0.25
    l.new(big.outputs[0], ramp.inputs[0])
    l.new(ramp.outputs[0], b.inputs["Base Color"])
    l.new(small.outputs[0], bump.inputs["Height"])
    l.new(bump.outputs[0], b.inputs["Normal"])
    b.inputs["Roughness"].default_value = rough
    b.inputs["Subsurface Weight"].default_value = scatter
    b.inputs["Subsurface Scale"].default_value = 0.03
    return m

def fused_body(name, balls, voxel=0.02, mat=None):
    """One continuous body from (centre, radii) ellipsoids, so it never looks like joined balls."""
    bpy.ops.object.select_all(action="DESELECT")
    parts = []
    for centre, radii in balls:
        bpy.ops.mesh.primitive_uv_sphere_add(segments=48, ring_count=24, location=centre)
        o = bpy.context.object
        o.scale = radii
        parts.append(o)
    for o in parts:
        o.select_set(True)
    bpy.context.view_layer.objects.active = parts[0]
    bpy.ops.object.join()
    o = bpy.context.object
    o.name = name
    bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)
    r = o.modifiers.new("fuse", "REMESH")
    r.mode, r.voxel_size = "VOXEL", voxel
    k = o.modifiers.new("soften", "SMOOTH")
    k.factor, k.iterations = 0.5, 12
    for x in ("fuse", "soften"):
        bpy.ops.object.modifier_apply(modifier=x)
    bpy.ops.object.shade_smooth()
    if mat:
        o.data.materials.append(mat)
    return o

def coat(body, count, length=0.12, radius=0.0009, lie=0.6, points=6, clumps=0.04,
         color=(0.6, 0.38, 0.12), seed=1, keep=None):
    """Real hair as curves, lying toward -X (the head looks to +X).
    keep(position) returns one number for both, or (how many, how long), each 0 to 1.
    Faces need many short hairs: (1, 0.25). Bare places: (0, 0)."""
    rng = np.random.default_rng(seed)
    me = body.data
    me.calc_loop_triangles()
    v = np.empty(len(me.vertices) * 3)
    me.vertices.foreach_get("co", v)
    v = v.reshape(-1, 3)
    t = np.empty(len(me.loop_triangles) * 3, int)
    me.loop_triangles.foreach_get("vertices", t)
    t = t.reshape(-1, 3)
    a, b, c = v[t[:, 0]], v[t[:, 1]], v[t[:, 2]]
    cr = np.cross(b - a, c - a)
    area = np.linalg.norm(cr, axis=1)
    i = rng.choice(len(t), count, p=area / area.sum())
    r1, r2 = np.sqrt(rng.random(count))[:, None], rng.random(count)[:, None]
    root = a[i] * (1 - r1) + b[i] * r1 * (1 - r2) + c[i] * r1 * r2
    nor = cr[i] / area[i][:, None]
    want = np.ones((count, 2)) if keep is None else np.array(
        [k if isinstance(k, tuple) else (k, k) for k in map(keep, root)], float)
    ok = rng.random(count) < want[:, 0]
    root, nor, size = root[ok], nor[ok], want[ok, 1]
    n = len(root)
    back = np.array([-1.0, 0, -0.15])
    flow = back - nor * (nor @ back)[:, None]
    flow += rng.normal(0, 0.18, (n, 3))
    if clumps:  # hairs in one small cell lean the same way
        cell = np.floor(root / clumps).astype(int)
        key = (cell * [73856093, 19349663, 83492791]).sum(1) % 9973
        flow += np.random.default_rng(seed + 1).normal(0, 0.25, (9973, 3))[key]
    L = length * size * rng.uniform(0.65, 1.15, n)
    s = np.linspace(0, 1, points)[None, :, None]
    P = root[:, None] + L[:, None, None] * (
        nor[:, None] * s * (1 - lie * s) + flow[:, None] * lie * s ** 1.6)
    hc = bpy.data.hair_curves.new(body.name + "_coat")
    hc.add_curves([points] * n)
    hc.points.foreach_set("position", P.astype(np.float32).ravel())
    rad = np.tile(radius * np.linspace(1, 0.15, points), n).astype(np.float32)
    hc.points.foreach_set("radius", rad)
    o = bpy.data.objects.new(hc.name, hc)
    bpy.context.collection.objects.link(o)
    o.matrix_world = body.matrix_world.copy()
    m = bpy.data.materials.new(hc.name)
    m.use_nodes = True
    nt = m.node_tree
    nt.nodes.clear()
    h = nt.nodes.new("ShaderNodeBsdfHairPrincipled")
    out = nt.nodes.new("ShaderNodeOutputMaterial")
    h.parametrization = "COLOR"
    h.inputs["Color"].default_value = (*color, 1)
    h.inputs["Roughness"].default_value = 0.35
    h.inputs["Random Roughness"].default_value = 0.2
    nt.links.new(h.outputs[0], out.inputs["Surface"])
    hc.materials.append(m)
    return o, n

def thin_mat(name, color, through=0.6):
    """Wings, petals, fins, ears: part of the light goes through."""
    m = bpy.data.materials.new(name)
    m.use_nodes = True
    nt = m.node_tree
    nt.nodes.clear()
    d = nt.nodes.new("ShaderNodeBsdfDiffuse")
    t = nt.nodes.new("ShaderNodeBsdfTranslucent")
    x = nt.nodes.new("ShaderNodeMixShader")
    o = nt.nodes.new("ShaderNodeOutputMaterial")
    for k in (d, t):
        k.inputs["Color"].default_value = (*color, 1)
    x.inputs[0].default_value = through
    nt.links.new(d.outputs[0], x.inputs[1])
    nt.links.new(t.outputs[0], x.inputs[2])
    nt.links.new(x.outputs[0], o.inputs["Surface"])
    return m

def light(name, at, to, power, size=1.0, color=(1, 1, 1)):
    d = bpy.data.lights.new(name, "AREA")
    d.energy, d.size, d.color = power, size, color
    o = bpy.data.objects.new(name, d)
    bpy.context.collection.objects.link(o)
    o.location = at
    o.rotation_euler = (Vector(to) - Vector(at)).to_track_quat("-Z", "Y").to_euler()
    return o

def sky(color=(0.3, 0.42, 0.55), strength=0.35):
    w = bpy.context.scene.world
    w.use_nodes = True
    b = next(x for x in w.node_tree.nodes if x.type == "BACKGROUND")
    b.inputs[0].default_value, b.inputs[1].default_value = (*color, 1), strength

def camera(at, focus, mm=100, fstop=4.0):
    d = bpy.data.cameras.new("cam")
    d.lens = mm
    d.dof.use_dof, d.dof.aperture_fstop, d.dof.aperture_blades = True, fstop, 7
    o = bpy.data.objects.new("cam", d)
    bpy.context.collection.objects.link(o)
    o.location = at
    o.rotation_euler = (Vector(focus) - Vector(at)).to_track_quat("-Z", "Y").to_euler()
    d.dof.focus_distance = (Vector(focus) - Vector(at)).length
    bpy.context.scene.camera = o
    return o

def leg_rig(name, hip, knee, foot):
    """Two bones and a fixed foot target: move the body and the foot stays."""
    a = bpy.data.armatures.new(name)
    o = bpy.data.objects.new(name, a)
    bpy.context.collection.objects.link(o)
    bpy.context.view_layer.objects.active = o
    bpy.ops.object.mode_set(mode="EDIT")
    u = a.edit_bones.new("upper")
    u.head, u.tail = hip, knee
    w = a.edit_bones.new("lower")
    w.head, w.tail = knee, foot
    w.parent, w.use_connect = u, True
    bpy.ops.object.mode_set(mode="OBJECT")
    e = bpy.data.objects.new(name + "_foot", None)
    bpy.context.collection.objects.link(e)
    e.location = foot
    k = o.pose.bones["lower"].constraints.new("IK")
    k.target, k.chain_count = e, 2
    return o, e

def render(path, frame=None, percent=100):
    s = bpy.context.scene
    if frame is not None:
        s.frame_set(frame)
    s.render.resolution_percentage, s.render.filepath = percent, path
    s.render.image_settings.file_format = "PNG"
    t = time.time()
    bpy.ops.render.render(write_still=True)
    return time.time() - t

def save(blend, glb=None):
    bpy.ops.wm.save_as_mainfile(filepath=blend)
    if glb:
        bpy.ops.export_scene.gltf(filepath=glb, export_format="GLB", export_apply=True)
```

### Small example

```python
from film_kit import *
new_scene(960, 540)
print("device:", pick_device())
film_settings(32)
skin = skin_mat("skin", (0.09, 0.06, 0.04))
body = fused_body("mouse", [((0, 0, .5), (.62, .42, .42)), ((.62, 0, .62), (.3, .26, .26)),
                            ((.88, 0, .55), (.14, .11, .1))], 0.025, skin)
hair, n = coat(body, 90000, 0.11, 0.0011, color=(.45, .27, .12),
               keep=lambda p: 0.25 if p[0] > .92 else (0.55 if p[0] > .6 else 1))
bpy.ops.mesh.primitive_plane_add(size=30)
bpy.context.object.data.materials.append(skin_mat("ground", (.16, .2, .06), .9, 0, 3))
light("key", (-2, -3, 4), (0, 0, .5), 420, 1, (1, .85, .65))
light("rim", (-1.5, 3, 2.5), (0, 0, .6), 300, 1)
sky()
camera((3.6, -3.4, 1.2), (.75, -.15, .62), 70, 2.8)
print("hairs", n, "seconds", render("test.png"))
save("test.blend", "test.glb")
```

This only proves that the tools work. A real subject needs all its parts, as in the next example.

### Ears, eyes, legs, paws, whiskers, tail

Save as `animal_parts.py` beside `film_kit.py`. `limb` also makes horns, branches, bird legs and fingers. For a cat or fox use `ear(..., point=0.8)`, for hooves use `limb` with a flat end.

```python
from film_kit import *

def _mesh(name, verts, faces, mat=None):
    me = bpy.data.meshes.new(name)
    me.from_pydata([tuple(map(float, v)) for v in verts], [], faces)
    me.update()
    o = bpy.data.objects.new(name, me)
    bpy.context.collection.objects.link(o)
    for p in me.polygons: p.use_smooth = True
    if mat: me.materials.append(mat)
    return o

def limb(name, pts, radii, mat=None, sides=20, steps=10, flat=1.0):
    """A smooth tapered tube through the points: leg, toe, claw, tail, horn, branch."""
    P, R = np.array(pts, float), np.array(radii, float)
    Q = np.vstack([2 * P[0] - P[1], P, 2 * P[-1] - P[-2]])
    C, W = [], []
    for i in range(len(P) - 1):
        a, b, c, d = Q[i:i + 4]
        for t in np.linspace(0, 1, steps, endpoint=False):
            C.append(0.5 * (2 * b + (c - a) * t + (2 * a - 5 * b + 4 * c - d) * t**2 + (3 * b - a - 3 * c + d) * t**3))
            W.append(R[i] + (R[i + 1] - R[i]) * (3 * t**2 - 2 * t**3))
    C, W = np.array(C + [P[-1]]), np.array(W + [R[-1]])
    T = np.gradient(C, axis=0); T /= np.linalg.norm(T, axis=1)[:, None]
    up = np.array([0, 0, 1.0]) if abs(T[0][2]) < 0.9 else np.array([0, 1.0, 0])
    V = []
    for c, w, t in zip(C, W, T):
        x = np.cross(t, up); x /= np.linalg.norm(x); y = np.cross(x, t); up = y
        for k in range(sides):
            g = 2 * np.pi * k / sides
            V.append(c + w * (np.cos(g) * x + flat * np.sin(g) * y))
    n = len(C)
    F = [(i * sides + k, i * sides + (k + 1) % sides, (i + 1) * sides + (k + 1) % sides, (i + 1) * sides + k)
         for i in range(n - 1) for k in range(sides)]
    F += [tuple(range(sides))[::-1], tuple((n - 1) * sides + k for k in range(sides))]
    return _mesh(name, V, F, mat)

def fuse(objects, voxel=0.012, soften=6):
    """Join parts into one skin, so that legs grow out of the body."""
    bpy.ops.object.select_all(action="DESELECT")
    for o in objects: o.select_set(True)
    bpy.context.view_layer.objects.active = objects[0]
    bpy.ops.object.join()
    o = bpy.context.object
    r = o.modifiers.new("fuse", "REMESH"); r.mode, r.voxel_size = "VOXEL", voxel
    k = o.modifiers.new("soften", "SMOOTH"); k.factor, k.iterations = 0.5, soften
    for x in ("fuse", "soften"): bpy.ops.object.modifier_apply(modifier=x)
    bpy.ops.object.shade_smooth()
    return o

def ear(name, base, tip, facing, width, mat, cup=0.35, point=0.0, thick=0.008, grid=28):
    """A cupped shell with a rolled rim. facing: where the opening looks. point: 0 round, 1 pointed."""
    base, tip, f = (np.array(x, float) for x in (base, tip, facing))
    up = tip - base; h = np.linalg.norm(up); up /= h
    f -= up * (f @ up); f /= np.linalg.norm(f); side = np.cross(up, f)
    V = []
    for i in range(grid):
        v = i / (grid - 1)
        w = np.sqrt(max(1e-4, 1 - (2 * (0.05 + 0.95 * v) - 1) ** 2)) * (1 - point * v * 0.8)
        for j in range(grid):
            u = 2 * j / (grid - 1) - 1
            deep = cup * width * (1 - u * u) * np.sin(np.pi * min(1, v * 0.8 + 0.2)) ** 0.7
            roll = 0.10 * width * max(0, abs(u) - 0.8) / 0.2
            V.append(base + up * h * v + side * u * w * width / 2 - f * (deep - roll) + f * 0.05 * width * np.sin(7 * v + 3 * u) * 0.25)
    F = [(i * grid + j, i * grid + j + 1, (i + 1) * grid + j + 1, (i + 1) * grid + j) for i in range(grid - 1) for j in range(grid - 1)]
    o = _mesh(name, V, F, mat)
    s = o.modifiers.new("thick", "SOLIDIFY"); s.thickness, s.offset = thick, 0
    b = o.modifiers.new("round", "SUBSURF"); b.levels = b.render_levels = 1
    return o

def eye(name, at, out, radius, skin, iris=(0.05, 0.025, 0.01), pupil=0.55):
    """Iris and pupil under a clear wet cornea, set into two lids. out: where it looks."""
    q = Vector(out).to_track_quat("Z", "Y")
    def ball(n, r, m):
        bpy.ops.mesh.primitive_uv_sphere_add(segments=48, ring_count=32, radius=r, location=at)
        o = bpy.context.object; o.name = n; o.rotation_euler = q.to_euler()
        bpy.ops.object.shade_smooth(); o.data.materials.append(m); return o
    m = bpy.data.materials.new(name); m.use_nodes = True
    n, l = m.node_tree.nodes, m.node_tree.links
    b = next(x for x in n if x.type == "BSDF_PRINCIPLED")
    c, s, r = n.new("ShaderNodeTexCoord"), n.new("ShaderNodeSeparateXYZ"), n.new("ShaderNodeValToRGB")
    mr = n.new("ShaderNodeMapRange"); mr.inputs["From Min"].default_value, mr.inputs["From Max"].default_value = -radius, radius
    l.new(c.outputs["Object"], s.inputs[0]); l.new(s.outputs[2], mr.inputs[0]); l.new(mr.outputs[0], r.inputs[0]); l.new(r.outputs[0], b.inputs["Base Color"])
    e = r.color_ramp.elements
    edge = 0.5 + 0.5 * np.cos(np.radians(75 * pupil))
    e[0].position, e[0].color = edge - 0.01, (*iris, 1)
    e[1].position, e[1].color = edge + 0.01, (0.002, 0.002, 0.002, 1)
    b.inputs["Roughness"].default_value = 0.25
    b.inputs["Coat Weight"].default_value, b.inputs["Coat Roughness"].default_value = 1.0, 0.02
    o = ball(name, radius, m)
    M = q.to_matrix()
    ring = []
    for k in range(13):
        g = 2 * np.pi * k / 12
        ring.append(np.array(at) + np.array(M @ Vector((radius * 0.93 * np.cos(g), radius * 0.80 * np.sin(g), radius * 0.42))))
    lid = limb(name + "_lid", ring, [radius * 0.2] * 13, skin, 12, 5)
    return o, lid

def paw(name, ankle, toe_dir, size, skin, claw, toes=4, spread=0.9):
    """Sole, toes with knuckles, and claws, standing on the height of the ankle's ground z = 0."""
    a, d = np.array(ankle, float), np.array(toe_dir, float); d[2] = 0; d /= np.linalg.norm(d)
    side, g = np.array([-d[1], d[0], 0]), np.array([a[0], a[1], 0])
    z = np.array([0, 0, 1.0])
    parts = [limb(name + "_sole", [a, g + z * size * .28 + d * size * .12, g + d * size * .75 + z * size * .15], [size * .2, size * .25, size * .22], skin, 16, 6, .75)]
    claws = []
    for k in range(toes):
        s = (k / (toes - 1) - 0.5) * spread if toes > 1 else 0
        t = d + side * s; t /= np.linalg.norm(t); L = size * (0.85 - 0.5 * s * s)
        r0 = g + d * size * .62 + side * size * s * .42 + z * size * .15
        parts.append(limb(f"{name}_toe{k}", [r0, r0 + t * L * .45 + z * size * .13, r0 + t * L * .9 - z * size * .05], [size * .12, size * .11, size * .085], skin, 12, 5))
        e = r0 + t * L * .88 - z * size * .03
        claws.append(limb(f"{name}_claw{k}", [e, e + t * size * .16 + z * size * .04, e + t * size * .3 - z * size * .08], [size * .05, size * .035, size * .004], claw, 10, 5))
    return parts, claws

def on_skin(body, near, sink=0.0):
    """The nearest point on the body and the direction out of it. Use it for eyes and whiskers."""
    ok, p, n, _ = body.closest_point_on_mesh(Vector(near))
    return np.array(p - n * sink), np.array(n)

def whiskers(name, roots, out, length=0.5, radius=0.0011, points=10, seed=3):
    """A few long stiff hairs. roots and out: one start point and one direction each."""
    rng = np.random.default_rng(seed); n = len(roots)
    r, d = np.array(roots, float), np.array(out, float); d /= np.linalg.norm(d, axis=1)[:, None]
    s = np.linspace(0, 1, points)[None, :, None]
    L = length * rng.uniform(0.6, 1.1, n)[:, None, None]
    P = r[:, None] + L * (d[:, None] * s + np.array([-0.25, 0, -0.18]) * s ** 2)
    hc = bpy.data.hair_curves.new(name); hc.add_curves([points] * n)
    hc.points.foreach_set("position", P.astype(np.float32).ravel())
    hc.points.foreach_set("radius", np.tile(radius * np.linspace(1, .1, points), n).astype(np.float32))
    o = bpy.data.objects.new(name, hc); bpy.context.collection.objects.link(o)
    m = bpy.data.materials.new(name); m.use_nodes = True
    b = next(x for x in m.node_tree.nodes if x.type == "BSDF_PRINCIPLED")
    b.inputs["Base Color"].default_value = (.55, .5, .45, 1); b.inputs["Roughness"].default_value = .3
    hc.materials.append(m); return o
```

### A whole mouse

Tested: 110,000 hairs, about a minute at 800 x 450 without a graphics card.

```python
from animal_parts import *
new_scene(800, 450); pick_device(); film_settings(20)
skin = skin_mat("skin", (.10, .065, .045))
pink = skin_mat("pink", (.42, .26, .21), .5, .06, 30)
claw = skin_mat("claw", (.35, .27, .2), .3, .2, 40)
earm = thin_mat("ear", (.42, .25, .19), .45)
P = [fused_body("mouse", [((0, 0, .46), (.60, .38, .38)), ((-.25, 0, .44), (.42, .40, .38)), ((.50, 0, .52), (.34, .27, .27)),
                          ((.74, 0, .47), (.22, .165, .16)), ((.90, 0, .43), (.10, .075, .07))], .02, skin)]
for y in (-1, 1):
    P.append(limb("hind", [(-.28, .27*y, .42), (-.12, .36*y, .26), (-.30, .35*y, .10)], [.21, .12, .055], skin))
    P.append(limb("fore", [(.42, .18*y, .38), (.40, .23*y, .20), (.47, .22*y, .08)], [.12, .065, .04], skin))
    for nm, a, sz in (("hind_paw", (-.30, .35*y, .09), .17), ("fore_paw", (.47, .22*y, .07), .115)):
        fuse(paw(nm + str(y), a, (1, .12*y, 0), sz, pink, claw)[0], .006, 3)
b = fuse(P, .014, 8)
b.data.materials.clear(); b.data.materials.append(skin)
EYE = {y: on_skin(b, (.70, .155*y, .60), .022) for y in (-1, 1)}
def keep(p):
    x, y, z = p
    if x > .95 or np.linalg.norm(p - EYE[1 if y > 0 else -1][0]) < .052: return (0, 0)
    if z < .13: return (.3, .12)
    f = min(1, max(0, (x - .45) / .40))
    return (1, 1 - .78*f if z > .22 else .4)
coat(b, 120000, .085, .0009, keep=keep, color=(.36, .22, .11), clumps=.03)
roots, out, rng = [], [], np.random.default_rng(5)
for y in (-1, 1):
    ear(f"ear{y}", (.47, .17*y, .70), (.40, .33*y, 1.0), (1, .45*y, .1), .30, earm)
    eye(f"eye{y}", EYE[y][0], EYE[y][1] + np.array([.25, 0, 0]), .046, skin)
    for k in range(14):
        roots.append(on_skin(b, (.87 + rng.uniform(-.05, .03), .12*y, .42 + rng.uniform(-.03, .03)))[0])
        out.append((.35, y, rng.uniform(-.25, .45)))
whiskers("whiskers", roots, out, .42)
limb("nose", [(.95, 0, .445), (.985, 0, .452), (1.0, 0, .448)], [.03, .028, .01], pink)
limb("tail", [(-.55, 0, .36), (-.85, .02, .16), (-1.2, 0, .045), (-1.45, -.35, .03), (-1.2, -.75, .025)],
     [.06, .045, .032, .02, .006], pink, 16, 14)
bpy.ops.mesh.primitive_plane_add(size=30)
bpy.context.object.data.materials.append(skin_mat("ground", (.17, .12, .07), .9, 0, 3))
light("key", (1.5, -3.2, 3.6), (.3, 0, .5), 330, 1, (1, .87, .7))
light("rim", (-2.5, 2.5, 2.6), (0, 0, .6), 420, 1)
sky()
camera((3.3, -4.2, 1.3), (0, -.1, .45), 58, 5.6)
render("mouse.png")
save("mouse.blend", "mouse.glb")
```

Still missing from this mouse before a close-up: nostrils and a mouth line, veins in the ears, wrinkles on the paws, dirt and uneven colors in the coat, and a real place to stand in.

## Movement

- Animate the body and the foot targets, not every bone. Heavy things move slowly. Nothing starts or stops at once, and breathing, eyes or wind never rest.
- Hair must follow the body. Parent the coat to the body for whole-body movement. If the skin bends, make the hair again from the bent body on each frame with the same seed and the same rest-position roots, or attach it to the surface, and check that it doesn't flicker.
- Loop: every movement has a period that divides the length, and the last frame isn't a copy of the first.
- Write frames as `frames/f_0001.png` and skip the ones that exist. Then:

```
ffmpeg -framerate 24 -i frames/f_%04d.png -c:v libx264 -crf 16 -pix_fmt yuv420p shot.mp4
ffmpeg -i shot.mp4 -vf "fps=12,scale=1200:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 shot.gif
```

## What to deliver

- `.blend`: everything, including hair, light and camera.
- `.glb`: shape and basic colors for the web or games. The kit's hair and node patterns aren't in it. If they're needed, turn the hair into geometry and bake the colors into image textures first, and say how large the file gets.
- PNG for a picture, MP4 and GIF for a shot.
- The script, so that the user can change and rerun it.

## Be honest

- Before a long render, time one finished frame, multiply by the number of frames, and tell the user.
- Say what a reviewer scored and what still looks computer-made. Never call it film quality because the code ran.
- If five rounds don't pass, offer distance, silhouette, another subject, or a model that the user supplies.
- Say what you didn't check, such as playing the file on another device.
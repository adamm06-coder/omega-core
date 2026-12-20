# Use case: an agent-designed gas turbine, then a casting

This note is a reading guide. It summarizes a prototyping story Connor Kapoor
posted, then describes only the Omega Core capabilities this repository
actually implements, and how someone would start from those tools. It does
not re-run the turbine, and it does not ship anyone else's manufacturing API.

Upstream repository:
[Gradient-Control-Laboratories/omega-core](https://github.com/Gradient-Control-Laboratories/omega-core).

## What the post described

On 20 December 2026, Connor Kapoor ([@connorkapoor](https://x.com/connorkapoor)),
founder of Digital Metal, posted that he had asked an AI to design a gas
turbine and then had the steel and aluminum parts cast and built. He wrote
that the agent was given three things:

1. Digital Metal's design-for-manufacturing (DFM) tool, exposed as a Model
   Context Protocol (MCP) server.
2. A 3D scan of a turbo cartridge, used as reference geometry.
3. Omega Core, which he called an implicit modeling kernel.

He reported that the agent specified the design, modeled it, and changed the
assembly so it could be manufactured. He wrote that the parts were cast on
Friday, assembled on Saturday, and hot-fired the day of the post. In the
thread he said Digital Metal cast the metal parts over a few days: an A356
aluminum compressor housing, and 17-4PH stainless for the turbine housing,
the combustion cans, and the manifolds. He credited Omega Core, from Gradient
Control Laboratories, for the design step, and singled out convergent
modeling: import the scan as a mesh and build implicit shapes around it.

That account is his. This repository does not contain the turbine model, the
scan, or a record of the hot fire.

- Thread start: [the original post](https://x.com/connorkapoor/status/2134779282475905320)
- Alloys and the casting shop: [follow-up](https://x.com/connorkapoor/status/2134779294891065804)
- Why he used Omega Core: [follow-up](https://x.com/connorkapoor/status/2134779297944457594)

## Why Omega Core fits agentic design

`omega-core` is a compiler and evaluation SDK for the Geometric Shape
Language (GSL). The README uses that name. The language text the compiler
prints (`program/preamble`) calls the same language the GCL Shape Language.
Either way, a part is a program: a field over an implicit point `p`, with
lengths in millimetres, not a boundary-representation file that an agent can
only poke through a kernel.

The compiler is Go (`module github.com/Gradient-Control-Laboratories/omega-core`).
A Python package wraps the same `gsl` program and can query a field without
embedding the compiler in Python. Agents already know how to read and edit
source, so the model, the sliders, and the checks live in one text file.

### Gradients, tolerances, and checks

The evaluator can answer questions about a document instead of only drawing
it. From the Python client and `gsl eval`:

- A sample returns the field's value and its spatial gradient at a point.
- Derivatives are ordinary expressions: `.dp` in space, `.dtime` in time, and
  `.d(name)` against a top-level scalar such as a slider. The Python notes
  describe `-f.d(var) / length(f.dp)` as how fast the surface moves along its
  normal when `var` grows.
- `certify` is an interval proof that an expression stays above a threshold
  over a box, including over every slider or over each value's `.tolerance`.
- The same interface reports bounds, extrema, volume brackets, and a point
  projected onto the surface.

Working tolerances are part of the model. A scalar can carry
`.tolerance`, set with `tolerance.limits` or `tolerance.symmetric` from
`stdlib/mechanical/tolerance`. That package also tabulates a subset of ISO
286 shaft and hole zones (grades IT5–IT7, nominal sizes over 6 mm up to
120 mm) and helpers such as `shaftDia`, `shaftZone`, `mostMaterialClaim`, and
`leastMaterialClaim`. `doc/tolerance.md` explains the split this repository
uses: the program describes the part as made, and a requirement is a claim
you ask `certify` to prove. Field queries can read the part as built, at
nominal coats, as made (coats and relief), or at max material.

These are properties of the GSL program. They are not a substitute for a
foundry's process window.

### Mesh import, for designing around a scan

Convergent modeling, in the sense the post used, is supported for STL meshes
that sit beside the `.gsl` file.

`importMesh` names an STL. Two forms appear in the compiler's built-in text:
a statement `importMesh 0 "cartridge.stl";` and an expression
`g = importMesh "cartridge.stl";`. The slot is then either placed or queried:

- `mesh(index)` or `mesh(index, placement)` puts the triangles in the scene.
  The built-in text says this is a scene declaration, not a signed-distance
  field, so it does not combine with `min`, `max`, or `remap`.
- `bvhSdf(index)` is the signed distance to those triangles (a bounding-volume
  hierarchy over the mesh, signed by the generalized winding number). It
  composes with the rest of GSL: offset, boolean, blend.
- `vdbSdf(index)` samples a narrow-band level set instead. The built-in text
  recommends it for large or detailed meshes, where walking every triangle is
  too slow. Resolution is a literal voxel divisor along the mesh's longest
  axis (default 256).

The loader in `internal/meshimport` reads STL only, from a filename next to
the document (no directory prefix). The viewer's asset upload refuses a name
that is not an `.stl` file. The Imports panel will also parse an OBJ in the
browser and write an `importMesh` line for it, but that name is not an STL,
so the compiler will not load it for `bvhSdf`, `vdbSdf`, or `mesh`. A scan
has to be meshed to STL before those calls can see it.

A wall just outside an imported cartridge, in millimetres, looks like this.
It is an illustration of the operations, not a turbine:

```gsl
importMesh 0 "cartridge.stl";

cartridge = bvhSdf(0);
// Negative only where the scan's distance is between 3 mm and 8 mm
// outside the surface (max is intersection).
shell = max(-(cartridge - 3), cartridge - 8);
return shell;
```

`cartridge - 3` is the scan grown by 3 mm. Negating that field is everything
outside the growth. `cartridge - 8` is negative inside an 8 mm growth.
Intersecting them leaves the 5 mm band between those two offsets. Replacing
`bvhSdf` with `vdbSdf` trades exact triangle distance for a baked band.

## Getting started

Two installs are documented. The Python wheel is the short path. A checkout
is how you build the Go toolchain yourself.

### Python package

The wheel on PyPI is the project `omega-core`. It installs the `gsl` command
and the `omega_core` module (Python 3.9+). Wheels exist for macOS (arm64 and
x86_64), glibc and musl Linux (x86_64 and arm64), and Windows x86_64. The
wheel's `compile` links its render library statically.

```bash
pip install omega-core
gsl viewer
```

`gsl viewer part.gsl` serves that file's folder and opens a WebGPU browser
on it. With no file, it opens the examples shipped in the package. Save
writes back to the folder. `python -m omega_core` runs the same CLI. The
wheel does not include `gsl serve`; the package README says `gsl viewer`
replaces it there.

Useful commands from that README:

| Command | Role |
| --- | --- |
| `gsl compile -t wgsl` (default), `stl`, `3mf`, `glb`, `png`, `tape`, `audio`, `ast`, `field` | Compile a model |
| `gsl render` | Shorthand for a PNG of the field |
| `gsl eval` | JSON field queries (values, gradients, `certify`, bounds, volume, mesh) |
| `gsl skill` | Language and library reference |
| `gsl export part.gsl -o dir` | Static viewer pages, no `gsl serve` |
| `gsl fix` | Rewrite legacy GSL syntax |

`import omega_core` then `Session()` / `document()` exposes the same queries
in Python. `omega_core.skill()` returns the text `gsl skill` prints.

### From a checkout

The repository README builds the CLI into `bin/` with `./tool/build-cli.sh`:

```bash
./tool/build-cli.sh
bin/gsl viewer
```

Building those native libraries from a fresh clone needs
`git submodule update --init --recursive` before `./tool/build-fidget.sh`.
`./tool/ensure-native-libs.sh` builds `librender` and `libmanifold_glue`
for the host; pass `--version vX.Y.Z` and it tries a prebuilt release
tarball for that tag first.

`bin/gsl serve` is the local HTTP server and WebGPU viewer host (`cmd/serve`).
`bin/gsl viewer [part.gsl]` opens a file, or the examples, in the default
browser. The viewer needs a browser with WebGPU. The example viewer's own
README also names Chrome 113+, Edge 113+, and Safari 18+ on macOS Sequoia,
and shows `go run ./cmd/serve --open`.

Pure Go packages (`parser`, `assembler`, `program`, `stdlib`, `backend/wgsl`,
`backend/audio`, `backend/tape`) build with no native library. Meshing
(`backend/mesh`) and the STL distance oracles link native code. A checkout
provisions `librender` and `libmanifold_glue` with `./tool/ensure-native-libs.sh`.

As a Go module, downstream code adds:

```bash
go get github.com/Gradient-Control-Laboratories/omega-core
```

### Having a model write GSL

`gsl skill` prints a reference generated from the compiler preamble and the
standard library's `///` comments: the language, the built-ins, and one line
per package. `gsl skill NAME` prints one package or built-in in full, and
`gsl skill --grep TEXT` searches. The Python package README says this text
is what a model should read before it writes GSL. `omega_core.skill("mechanical/tolerance")`
is the same document for one package.

`skill/README.md` describes a separate Claude agent skill, built from the
manylinux x86_64 wheel (`go run ./tool/skillzip -wheel …`). It bundles `gsl`
and `compile` so a Claude code-execution sandbox can render, mesh, and call
`gsl eval` without a separate install. That zip is a distribution of this
toolchain, not a different modeler.

A practical loop that stays inside this repository:

1. Read `gsl skill` (or `omega_core.skill()`) before generating a file.
2. Open it with `gsl viewer` and edit the same source the agent edits.
3. Ask `gsl eval` for gradients, a `certify` result, or a mesh, and feed the
   JSON back to the agent.
4. Export watertight meshes with `gsl compile -t stl`, `-t 3mf`, or `-t glb`
   when a process needs triangles. Each top-level `return` value is its own
   body.

## DFM tools and reference scans

Omega Core does not include Digital Metal's DFM MCP, and this repository
does not call it. Digital Metal publishes a page for a hosted MCP that
checks castability and can quote their casting service:

[Digital Metal MCP documentation](https://www.digitalmetal.io/resources/mcp)

That page describes their service (an HTTP MCP endpoint on their site). It
is not an open-source package in this tree, and nothing here vendors it.
Treat manufacturing limits, draft, wall thickness, and price as questions
for a DFM tool you actually have — their hosted server if you choose it, or
another checker — and treat the answers as constraints the agent writes into
GSL. The standard library's `material/process/cast` package
(`sandCast`, `dieCast`, `investmentCast`) describes as-cast
surface relief for rendering and for tolerance queries. It is not a foundry
rule set.

The scan is input data. Convert it to a watertight STL, put that file next
to the `.gsl` source, and import it with `importMesh`. Use `bvhSdf` or
`vdbSdf` when the new part has to be an implicit built around the scan.
`mesh()` only places the triangles. Bodies that should become separate
castings are separate top-level returns, so `gsl compile -t 3mf` or `-t glb`
keeps them as separate objects.

## Announcement

Gradient Control Laboratories' release note for Omega Core is Blake Courter's
post of 8 December 2026, "Gradient Control Laboratories releases Omega Core":

- Article: [blakecourter.com/2026/12/08/omega-core.html](https://www.blakecourter.com/2026/12/08/omega-core.html)
- Post: [x.com/bcourter/status/2130494664063307801](https://x.com/bcourter/status/2130494664063307801)

No separate announcement page on gradientcontrol.com was found while writing
this note. The article is the release write-up his announcement links to.
Where it and this repository disagree about a command or a feature, follow
the repository.

## License

`LICENSE` is the MIT License for code and data authored in this repository,
copyright 2026 Gradient Control Laboratories, LLC. The same file says
third-party components keep their own licenses; those are listed in
`THIRD_PARTY_NOTICES.md`. The README states the same split. GitHub's
repository metadata nevertheless reports the license as **Other**
(`spdx_id` NOASSERTION). The Python wheel's declared license is a
conjunction (MIT plus the licenses of code the programs link, including
MPL-2.0, Apache-2.0, and BSD-3-Clause); see `python/omega-core/pyproject.toml`
and the wheel's third-party license list.

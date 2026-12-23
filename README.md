# GameForge Skills 🎮🎬

**Agent Skills for Blender and Unreal Engine: game development and animation.**

Each skill is a folder with a `SKILL.md` file that teaches an AI coding agent (Claude Code and other Agent Skills compatible tools) how to do one production task properly: which API to call, in what order, what to check, and what commonly breaks.

> **Status:** early development. The catalog below shows what exists and what is planned.

## Contents

- [Why this repo](#why-this-repo)
- [Skill catalog](#skill-catalog)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Pipeline: Blender to Unreal](#pipeline-blender-to-unreal)
- [Writing a skill](#writing-a-skill)
- [Safety](#safety)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Why this repo

General-purpose agents often write Blender or Unreal scripts that look right and fail: outdated APIs, wrong units, flipped axes, broken rigs after export. These skills capture the steps and checks that prevent this.

## Skill catalog

Status: ⬜ planned · 🟨 in progress · ✅ tested

### Blender

| Skill | What it does | Use | Status |
|---|---|---|---|
| `blender-scene-setup` | Units, collections, naming, cameras, lights | Both | ⬜ |
| `blender-modeling` | Hard-surface and low-poly modeling with `bpy` | Game | ⬜ |
| `blender-uv-texturing` | UV unwrap, PBR materials, texture baking | Game | ⬜ |
| `blender-rigging` | Armatures, weight painting, IK/FK | Both | ⬜ |
| `blender-animation` | Keyframes, curves, actions, walk cycles | Animation | ⬜ |
| `blender-geometry-nodes` | Procedural props and environments | Both | ⬜ |
| `blender-rendering` | EEVEE/Cycles settings, batch rendering | Animation | ⬜ |
| `blender-game-export` | FBX/glTF export with validation | Game | ⬜ |

### Unreal Engine

| Skill | What it does | Use | Status |
|---|---|---|---|
| `unreal-project-setup` | Folder layout, naming, plugins, source control | Both | ⬜ |
| `unreal-asset-import` | Automated import and post-import checks | Both | ⬜ |
| `unreal-level-design` | Actor placement, blockouts, PCG | Game | ⬜ |
| `unreal-materials` | Master materials and instances | Both | ⬜ |
| `unreal-blueprints` | Gameplay Blueprint patterns | Game | ⬜ |
| `unreal-animation` | Anim Blueprints, state machines, retargeting | Game | ⬜ |
| `unreal-sequencer` | Cinematics, camera cuts | Animation | ⬜ |
| `unreal-movie-render` | Movie Render Queue batch output | Animation | ⬜ |
| `unreal-optimization` | Profiling, LODs, Nanite, draw calls | Game | ⬜ |

### Cross-tool

| Skill | What it does | Status |
|---|---|---|
| `blender-to-unreal` | Export, import and verify meshes, rigs and animation | ⬜ |
| `asset-qa` | Check scale, pivots, naming, poly budget, textures | ⬜ |

## Repository structure

```
gameforge-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── skills/
│   ├── blender/
│   │   └── blender-animation/
│   │       ├── SKILL.md          # required
│   │       ├── scripts/          # runnable Python
│   │       ├── references/       # longer docs, read on demand
│   │       └── assets/           # templates, presets
│   ├── unreal/
│   └── pipeline/
├── templates/
│   └── SKILL_TEMPLATE.md
├── examples/                     # sample prompts and expected results
└── tests/                        # headless script checks
```

## Requirements

| Tool | Target version | Notes |
|---|---|---|
| Blender | 5.2 LTS | 5.3 is the newer non-LTS release |
| Unreal Engine | 5.8 or later | Enable **Python Editor Script Plugin** |
| AI agent | Any with Agent Skills support | e.g. Claude Code |
| MCP server | Optional | Lets the agent control a running editor |

Unreal Engine 5.8 introduced an experimental official MCP plugin. For Blender, MCP servers such as the community `blender-mcp` project are available. Skills should also work as plain scripts without MCP.

## Quick start

**1. Clone**

```bash
git clone https://github.com/<your-username>/gameforge-skills.git
cd gameforge-skills
```

**2. Install a skill** (Claude Code example; use `.claude/skills/` inside a project for project-only use)

```bash
mkdir -p ~/.claude/skills
cp -r skills/blender/blender-animation ~/.claude/skills/
```

The skill folder must sit directly inside `skills/`, not under a `blender/` subfolder.

**3. Ask the agent**

> "Create a 24-frame bouncing ball animation with squash and stretch in Blender."

**4. Run scripts without a UI**

```bash
# Blender
blender -b scene.blend --python path/to/script.py -- --frames 24
```

For Unreal, run scripts from **Tools → Execute Python Script** in the editor.

> Scripts are added with each skill. Planned skills have no files yet.

## Pipeline: Blender to Unreal

Checks the `blender-to-unreal` skill will enforce:

| Area | Check |
|---|---|
| Scale | Blender works in meters, Unreal in centimeters. Verify a known-size object after import. |
| Axes | Blender is Z-up, right-handed. Unreal is Z-up, left-handed. Verify forward direction. |
| Transforms | Apply rotation and scale before export. |
| Rig | One root bone; deform bones only. |
| Animation | Matching frame rate; one clearly named clip per action. |
| Naming | `SM_` static mesh, `SK_` skeletal mesh, `A_` animation, `M_` material, `T_` texture |

## Writing a skill

Copy this into `skills/<tool>/<skill-name>/SKILL.md`:

```markdown
---
name: blender-animation
description: Create and edit keyframe animation in Blender with Python. Use when
  the user asks to animate objects, characters or cameras, build walk cycles,
  or adjust timing and easing.
---

# Blender animation

## Before you start
- Check the Blender version (`bpy.app.version`).
- Confirm frame rate and frame range.

## Workflow
1. Inspect the scene and list the target objects.
2. Block key poses with `keyframe_insert`.
3. Adjust interpolation and easing.
4. Scrub key frames and verify the poses.

## Gotchas
- Blender 5.0 removed `action.fcurves`. Access curves through action
  layers, strips and channelbags.

## Done when
- Keys exist on the expected frames and the loop has no visible pop.
```

Guidelines:

- One skill, one job. Keep `SKILL.md` under 500 lines.
- The `description` says **what** it does and **when** to use it.
- Put repeatable work in `scripts/`, long explanations in `references/`.
- State the tested versions.
- Mark a skill ✅ only after running it in the real application.

## Safety

Skills can run Python inside your editor with access to your files.

- Read scripts before running them, especially from pull requests.
- Commit or back up your project first.
- Keep MCP servers bound to localhost.
- Never commit API keys, paid assets or files you don't have the right to share.

## Roadmap

- [ ] **v0.1:** template, `blender-scene-setup`, `blender-animation`, `blender-game-export`
- [ ] **v0.2:** `unreal-asset-import`, `blender-to-unreal`, `asset-qa`
- [ ] **v0.3:** rigging, Sequencer and rendering skills
- [ ] **v1.0:** all catalog skills tested, with examples and CI

## Contributing

1. Fork and create a branch: `skill/<skill-name>`.
2. Add your skill using the template above.
3. Test it and note the Blender or Unreal version.
4. Open a pull request with a screenshot or short clip of the result.

Bug reports and skill requests are welcome in Issues.

## License

MIT. See [LICENSE](LICENSE).

---

*This is an independent community project, not affiliated with or endorsed by the Blender Foundation or Epic Games. Blender and Unreal Engine are trademarks of their respective owners.*

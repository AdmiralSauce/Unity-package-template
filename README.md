# Unity Package Template

A GitHub template repository for creating Unity packages compatible with Unity 6.3+.

---

## Using This Template

Click **Use this template** on GitHub to create a new repository, then follow the steps below to turn your existing code into a distributable Unity package.

---

## Step 1 — Rename Everything

Before moving any code in, do a find-and-replace across the whole repo:

| Placeholder | Replace with |
|---|---|
| `yourcompany` | Your name or org (lowercase, no spaces) |
| `your-package-name` | Your package slug (lowercase, hyphens only) |
| `YourCompany` | Your namespace prefix (PascalCase) |
| `YourPackageName` | Your package name (PascalCase) |

Files that need updating:
- `package.json` — `name`, `displayName`, `description`, `author`, URLs
- All `.asmdef` filenames and their contents (`name`, `rootNamespace`)
- Editor `.asmdef` — update the `references` GUID after renaming the Runtime asmdef (see Step 3)
- `CHANGELOG.md`, `README.md`, `Documentation~/` — cosmetic, but do it now while it's easy

---

## Step 2 — Move Your Code In

Copy your scripts into the correct folders based on what they do:

| Code type | Folder |
|---|---|
| MonoBehaviours, ScriptableObjects, runtime systems | `Runtime/` |
| Custom Editors, PropertyDrawers, EditorWindows | `Editor/` |
| EditMode and PlayMode tests | `Tests/Editor/` or `Tests/Runtime/` |

**Rules to follow:**
- Do not put Editor-only code (anything using `UnityEditor.*`) inside `Runtime/`. It will break builds.
- If a runtime script needs conditional editor behaviour, guard it with `#if UNITY_EDITOR`.
- Assets (materials, prefabs, textures) that ship with the package go in `Runtime/` alongside the scripts that use them. Give them a logical subfolder, e.g. `Runtime/Prefabs/`, `Runtime/Textures/`.

---

## Step 3 — Fix the Assembly Definition References

After moving code in, Unity needs to know how the assemblies relate to each other.

### Update the Editor asmdef reference

1. In Unity, select your `Runtime/` `.asmdef` file and note its **GUID** from the `.meta` file, or just use the object picker in the Inspector.
2. Open `Editor/com.yourcompany.your-package-name.Editor.asmdef`.
3. In the `references` array, replace the placeholder GUID with your Runtime asmdef's actual GUID:

```json
"references": [
    "GUID:a1b2c3d4e5f6..."
]
```

### Update the Test asmdefs

Each test asmdef needs to reference the assembly it is testing:

- `Tests/Runtime/` asmdef → reference your **Runtime** asmdef
- `Tests/Editor/` asmdef → reference both your **Runtime** and **Editor** asmdefs

Also confirm both test asmdefs have the test flag set:

```json
"optionalUnityReferences": ["TestAssemblies"]
```

---

## Step 4 — Verify in Unity

Open a Unity 6.3+ project that does **not** already contain this code, then install your package locally:

1. Open **Window → Package Manager**
2. Click **+** → **Add package from disk...**
3. Navigate to your package folder and select `package.json`

Unity will compile all four assemblies. Check the Console for errors before continuing.

**Common issues at this stage:**

| Error | Likely cause |
|---|---|
| `Assembly has missing references` | GUID in an asmdef is wrong or stale — re-link it |
| `UnityEditor type in Runtime assembly` | Editor-only code is in `Runtime/` — move it or add `#if UNITY_EDITOR` |
| `Duplicate assembly name` | Another package in the project uses the same asmdef `name` — rename yours |

---

## Step 5 — Add Samples (Optional)

If you want users to be able to import example scenes or scripts via the Package Manager:

1. Create a subfolder under `Samples~/`, e.g. `Samples~/QuickStart/`
2. Add your example assets and scripts there
3. Register each sample in `package.json`:

```json
"samples": [
    {
        "displayName": "Quick Start",
        "description": "A minimal example showing basic usage.",
        "path": "Samples~/QuickStart"
    }
]
```

Samples are **not** compiled as part of the package. They are copied into the consuming project's `Assets/Samples/` folder on demand, so they can use any namespace or asmdef they like.

---

## Step 6 — Write the Changelog and Bump the Version

Before tagging a release, update `CHANGELOG.md` and set the version in `package.json`. Unity packages follow [Semantic Versioning](https://semver.org/):

| Change type | Version bump |
|---|---|
| Bug fix, no API change | Patch — `1.0.0` → `1.0.1` |
| New feature, backwards compatible | Minor — `1.0.0` → `1.1.0` |
| Breaking API change | Major — `1.0.0` → `2.0.0` |

---

## Step 7 — Tag and Publish

Unity's Package Manager can install packages directly from a Git URL. Once your code is pushed and the version is set:

1. Tag the commit with the version number:
```bash
   git tag 1.0.0
   git push origin 1.0.0
```

2. Users can then install via **Add package from git URL...**:
```
   https://github.com/YourUsername/your-package-repo.git#1.0.0
```

   Or without a tag to always pull the latest `main`:
```
   https://github.com/YourUsername/your-package-repo.git
```

> If your repository is private, users will need Git credentials or an SSH key configured. Consider making the package public or hosting on a scoped registry for wider distribution.

---

## Repository Structure Reference

```
com.yourcompany.your-package-name/
├── package.json                  # Package manifest
├── README.md                     # This file
├── CHANGELOG.md                  # Version history
├── LICENSE.md                    # License terms
├── Runtime/                      # Compiled into player builds
│   └── *.asmdef
├── Editor/                       # Editor-only, stripped from builds
│   └── *.asmdef
├── Tests/
│   ├── Runtime/                  # PlayMode tests
│   │   └── *.asmdef
│   └── Editor/                   # EditMode tests
│       └── *.asmdef
├── Documentation~/               # Excluded from asset pipeline
└── Samples~/                     # Excluded; imported on demand
```
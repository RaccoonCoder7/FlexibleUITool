# Flexible UI Tool

**One Unity UI prefab for portrait, square and landscape screens.**

Build your screen in portrait as usual. Press **Landscape** or **Square**, move things where they should go on that screen, and save. The same prefab now shows the right layout on phones, foldables and tablets, in either orientation, switched automatically at runtime from the screen's aspect ratio.

![The same prefab shown on a portrait phone, an opened foldable and a landscape phone. Each colored block keeps its name but moves to a different place on each screen.](Documentation~/screens.png)

<sub>A copy of the tutorial sample prefab with square and landscape layouts made by the tool, rendered by its own `render` command. The portrait layout is the prefab itself; the other two are stored in the same prefab.</sub>

[![Unity 6](https://img.shields.io/badge/Unity-6000.0%2B-black?logo=unity)](https://unity.com/)
[![uGUI](https://img.shields.io/badge/UI-uGUI-blue)](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/index.html)
[![Version](https://img.shields.io/badge/version-1.0.14-green)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE.md)

```
https://github.com/RaccoonCoder7/FlexibleUITool.git#v1.0.14
```

---

## Why

A mobile game designed in portrait usually has to run somewhere else too: tablets, foldables, a phone turned sideways. The common answers are all costly:

- **One prefab per orientation**: every text, sprite and button change has to be made two or three times, and the copies drift apart.
- **Layout code** that moves things on rotation: hard to see, hard to tweak, and designers cannot touch it.
- **Anchors alone**: fine for stretching, but a landscape screen usually needs a different arrangement, not a wider portrait one.

Flexible UI Tool keeps **one prefab**. The prefab itself is the portrait layout. For the other screens it stores only *what is different* (positions, sizes, anchors, scale, visibility, Layout Group settings) as data in a `FlexibleLayout` component. Everything else (new objects, sprites, text, colors) is shared by every screen, so you change it once.

## How it works

```mermaid
flowchart LR
    P["UI prefab<br/>(the portrait layout)"] --> FL["FlexibleLayout component<br/>square: only what differs<br/>landscape: only what differs"]
    FL --> R{"At runtime:<br/>screen aspect ratio"}
    R -->|"up to 0.8"| A["Portrait layout"]
    R -->|"0.8 to 1.25"| B["Square layout<br/>(foldables, tablets)"]
    R -->|"1.25 and wider"| C["Landscape layout"]
```

| Screen | Aspect ratio (width / height) | Typical devices |
|---|---|---|
| **Portrait** (base) | up to 0.8 | phones held upright |
| **Square** | 0.8 to 1.25 | opened foldables, tablets |
| **Landscape** | 1.25 and wider | phones turned sideways, tablets in landscape |

The ranges, work resolutions and grids are project settings you can change. A small margin at each boundary stops the layout from flickering, and the layout switches live when the device rotates or the window is resized.

## Features

**Edit each screen directly in Prefab Mode**
- `Portrait` / `Square` / `Landscape` buttons in the Scene view and in the tool window. Switching screens saves your work; nothing is lost.
- Move, resize, show or hide objects with the normal Unity tools, then press Ctrl+S. Objects you do not touch keep their portrait layout.
- Select an object to see whether it has its own layout on this screen; `Back to Portrait` resets it.
- The Game view follows the screen you are editing, and scenes show the matching layout even while the editor is stopped.

**Place on a grid (optional)**
- Drag over grid cells in the Scene view to place an object; it then follows other screen sizes cleanly (stretch, stick to an edge, or center).
- `Shrink to fit the cells` keeps an object's portrait shape and scales it to fit (popups, pictures, button rows), recalculated at runtime.
- `Pin to` a corner or edge of the SafeArea, move several objects as one group, and reuse arrangements with roles and templates.

**Preview and Check**
- **Preview** the prefab on any device, with its notch and home-indicator area, or drag the window edge to watch the layout switch.
- **Check** many phones and tablets at once and get a list of real problems: objects off screen, overlaps, buttons covered by another picture, controls under a notch, squashed objects, lists that cut off their items, panels the game opens later, and buttons hidden under a menu bar that lives in another prefab.
- Issues the portrait design already had can be hidden, so you only see what the other screens added.

**Bring in an existing project**
- `Make the scene's UI Flexible UI` converts a scene in one step: canvas scalers, full-screen prefabs (nested ones too), and UI placed straight in the scene (saved as prefabs that look the same).
- Your existing prefabs become the portrait layout. Nothing has to be rebuilt.

**Runtime components**
- `Flexible Canvas Scaler` keeps the portrait scaling rule you already had, and scales square and landscape screens by the short side so UI keeps its real size when the device rotates.
- `Flexible Safe Area` keeps controls away from notches and home indicators, with a hook to correct the safe area (for example an Android status bar drawn over the game).

**Auto-layout with AI (optional)**
- One button in the Edit tab makes the landscape and square layouts of the open prefab with Claude Code on your PC, using your own Claude subscription. No API key, no terminal.
- Add plain-language instructions ("put the menu buttons on the right in landscape"), review the result on each screen, fix it by hand, or undo it in one click. The tool runs its own check on the result.

**Coding agents (optional)**
- A command line (`flexui.ps1`) lets an agent in a terminal read, change, render and check layouts while Unity stays open. Tell your agent "Read `Library/FlexibleUITool/AGENTS.md`" (the editor writes it there when the project opens) and it shows a menu.

**Easy to learn**
- A 2-minute tutorial inside the tool window highlights where to click and moves on by itself. No AI needed.
- The editor UI is in English, Korean and Japanese (`Auto` follows the Unity editor language).

## Requirements

- Unity 6 (`6000.0` or later; tested on Unity 6.3) and uGUI (`com.unity.ugui`, installed with the package).
- `git` installed on the machine, so Unity can fetch the package.
- Landscape only appears if the app may rotate: set `Player Settings > Resolution and Presentation > Default Orientation` to `Auto Rotation`. A portrait-only app still gets the square screen on foldables and tablets.
- Optional: Claude Code and a paid Claude plan (Pro, Max, Team or Enterprise) for Auto-layout with AI. Windows PowerShell for the agent command line.

No dependency on your project's code. Assemblies: `FlexibleUITool.Runtime`, `FlexibleUITool.Editor`.

## Installation

In Unity: `Window > Package Management > Package Manager` > `+` > `Install package from git URL...` and paste:

```
https://github.com/RaccoonCoder7/FlexibleUITool.git#v1.0.14
```

Or add it to `Packages/manifest.json`:

```json
"dependencies": {
  "com.raccooncoder7.flexibleuitool": "https://github.com/RaccoonCoder7/FlexibleUITool.git#v1.0.14"
}
```

Leave out `#v1.0.14` to get the newest commit instead of a release. Everything the tool creates in your project stays in `Assets/FlexibleUITool/`.

## Quick start

1. Open `Tools > FlexibleUITool > Tutorial` and follow it (about 2 minutes), **or**:
2. Open a UI prefab in Prefab Mode and open `Tools > FlexibleUITool > Flexible UI Window`. The first time, press `Set up this prefab`.
3. Press `Landscape`, move objects where they belong on that screen, and press Ctrl+S. Do the same for `Square` if you need it.
4. Open the `Check` tab and press `Run check` to see the prefab on many devices.
5. Press Play and switch the Game view between a portrait and a landscape size: the layout switches by itself.

For a whole existing scene, open it, open the Flexible UI window with no prefab open, and press `Make the scene's UI Flexible UI` in the Edit tab.

## Using it from code

Most projects need no code. When something outside the UI should follow the screen (a camera, for example), listen to the layout:

```csharp
using FlexibleUITool;
using UnityEngine;

public class CameraForScreen : MonoBehaviour
{
    [SerializeField] private FlexibleLayout layout;

    private void OnEnable() => layout.ProfileChanged += OnProfileChanged;
    private void OnDisable() => layout.ProfileChanged -= OnProfileChanged;

    private void OnProfileChanged(FlexibleLayout changed)
    {
        bool landscape = changed.CurrentProfile.id == "landscape";
        // move or zoom the camera for this screen
    }
}
```

To correct the safe area (for example when an Android status bar is drawn over the game and Unity leaves it out of `Screen.safeArea`), set this once at startup. Every `Flexible Safe Area` follows the rect it returns:

```csharp
FlexibleSafeArea.AdjustSafeArea = safe =>
{
    float top = Mathf.Max(Screen.height - safe.yMax, statusBarHeight); // notch or status bar, whichever is larger
    return Rect.MinMaxRect(safe.xMin, safe.yMin, safe.xMax, Screen.height - top);
};
```

## Good to know

- Only layout is per screen: RectTransform values, active state, Layout Group and Content Size Fitter settings. New objects, sprites, text and colors are shared by every screen.
- Do not give a per-screen layout to objects that code or animation moves; switching screens overwrites them. Give it to their parent container instead.
- The prefab file always holds the portrait layout plus, for each other screen, only the objects that differ, so the file stays small and diffs stay readable.
- Works with uGUI (Canvas-based UI), not UI Toolkit.

## Documentation

| File | What is in it |
|---|---|
| [`MANUAL.md`](MANUAL.md) | Full manual: installation, quick start, setup for existing projects, the tool window, tutorial, AI and agent usage, reference, FAQ |
| [`AGENTS.md`](AGENTS.md) | Instructions and command reference for coding agents |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version |

## License

MIT. See [`LICENSE.md`](LICENSE.md).

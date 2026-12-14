# Layout Profiles: One UI for Every Screen

A phone held upright, the same phone turned sideways, a tablet, an ultrawide monitor, a browser window someone keeps resizing — your game will be shown on all of them. Anchors alone stretch a landscape menu onto a portrait phone; they don't rearrange it. **Layout profiles** do. You name the shapes your game is designed for (*Landscape*, *Portrait*, ...), and Comet picks the right one every frame from the shape of the game area. Each entity can keep different values per profile, and whole widgets can move to a different place of the screen when the profile changes — all authored visually, with no code.

![The same menu in the Landscape and Portrait layout profiles: side by side in Landscape, stacked in Portrait.](/tutorials/layout-profiles-hero.png)

> [!NOTE]
> This tutorial builds on [Building User Interfaces](/tutorials/ui-system). It assumes you know what a Canvas, a RectTransform and a Horizontal/Vertical Layout are. Every example here uses only Comet's default UI widgets.

## The idea in one minute

Four pieces work together:

1. **Layout profiles** (Project Settings) — named ranges of *aspect ratio* (width ÷ height). At any moment exactly one profile is **active**.
2. **Layout Profile Overrides** (a behaviour) — the values an entity uses in each profile other than its base: other anchors, another layout direction, another padding, disabled in one profile...
3. **Layout Slot** and **Layout Slot Content** (two behaviours) — a widget is *moved* to a different parent when the profile changes, so one widget serves every layout without being duplicated.
4. **Helpers** that follow the screen by themselves: **Safe Area**, **Aspect Ratio Fitter** and **Camera Fit**.

A project with no profile behaves exactly as before: one layout, no switching. You opt in by adding profiles.

## Project Settings → Layout Profiles

Open **Project Settings → Layout Profiles**. A new project has no profile; the quickest start is **Add Landscape And Portrait**, which creates the two standard ones:

| Profile | Min Aspect | Max Aspect | Reference Resolution | Device Orientations |
|---------|-----------|-----------|----------------------|---------------------|
| Landscape | 1 | 0 (no limit) | 1920 × 1080 | Landscape Left, Landscape Right |
| Portrait | 0 | 1 | 1080 × 1920 | Portrait, Portrait Upside Down |

![Project Settings → Layout Profiles with the Landscape and Portrait profiles and two slot tags.](/tutorials/layout-profiles-settings.png)

Profiles are shown as tabs. **Add Profile** appends one, **Order Profiles** opens a list to change their priority, **Remove Profile** deletes the selected one, and each tab has these fields:

| Field | Meaning |
|-------|---------|
| **Name** | The name scripts use (`Window::IsLayoutProfile("Portrait")`). Everything else stores the profile's internal **id**, so renaming or reordering profiles never breaks a scene. |
| **Min Aspect** | Smallest width ÷ height the profile is active at (inclusive). |
| **Max Aspect** | Width ÷ height the profile stops at (exclusive). `0` means no upper limit. |
| **Reference Resolution** | The resolution the UI of this profile is designed at. Canvases set to follow the profile use it (see below). |
| **Screen Match** | How those canvases match the screen to the reference: *Width Or Height* (with a **Match** slider, 0 = width, 1 = height), *Expand* or *Shrink*. |
| **Device Orientations** | The orientations a phone or tablet may rotate to while this profile is allowed. Only orientations also enabled in the Window settings are used. |

Two more settings sit above the tabs:

- **Hysteresis** (default `0.05`) — how far past its range the active profile is kept. Without it, a window resized right on the boundary between two profiles would flicker between them.
- **Slot Tags** — the names that Layout Slots and Layout Slot Contents pick from (`Menu`, `News`, `Header`...). Type a name and press **Add Tag**; double-click a tag to rename it. Slots keep the tag's id, so a rename is applied everywhere at once.

> [!TIP]
> More than two profiles are fine. A common third one is *Tablet* (aspect `1.2` to `1.5`) placed **before** Landscape: when two ranges overlap, the profile that comes first wins.

### How the active profile is picked

Every frame Comet measures the game area and runs three steps:

1. If the current profile still contains the aspect, widened by the hysteresis, it stays.
2. Otherwise the **first** allowed profile (in the order of the list) whose range contains the aspect wins.
3. If no range contains it, the allowed profile whose range is **closest** wins.

So turning a phone, resizing a window or picking another size in the editor's Game panel switches the profile while the game runs.

### Limiting a scene to some profiles

Not every scene needs every layout. A match scene may be landscape-only while the menus support both. Select the scene asset and set its **Layout Profiles** field: with *All* it switches between every profile; with a selection it only uses those while it is loaded, and on Android and iOS the device only rotates to the orientations those profiles allow.

Scripts can narrow it further at runtime with `Window::SetAllowedLayoutProfiles()` and go back to the scene's list with `Window::ClearAllowedLayoutProfiles()`.

### Black bars past a profile's range

In **Project Settings → Window**, set **Viewport Aspect Ratio** to **Layout Profile**. When the game area has a shape that no allowed profile covers — a landscape-only scene on a portrait screen, say — the game keeps the nearest allowed shape and fills the rest of the window with bars, instead of stretching.

## Making a canvas follow the profile

A **Canvas** in *Screen Space* scaled with **Scale With Screen Size** has a **Reference** field:

- **Layout Profile** — the reference resolution and screen match come from the active profile. The inspector shows which ones are in use right now (for example `Portrait: 1080 x 1920, Expand`).
- **Custom** — the canvas uses its own Reference Resolution and Screen Match Mode. This is the default for a new canvas, so older scenes keep working unchanged.

![A Canvas whose Reference follows the active layout profile.](/tutorials/layout-profiles-canvas.png)

Use **Layout Profile** for the canvases of screens that change shape: the UI is then designed at 1920 × 1080 in Landscape and at 1080 × 1920 in Portrait, so a 40-pixel button is the same physical size in both.

## Previewing profiles in the editor

You don't need a phone to work on a portrait layout. The size picker of the **Game** panel decides which profile is active in the editor: *16:9 Aspect* or *Full HD* selects Landscape, while *9:16 Aspect (Vertical)*, *9:20 Aspect (Mobile)* or *iPhone 12/13 (390x844)* select Portrait. Custom sizes you add to the picker count too. The swap is instant, in edit mode as well as in play mode.

## Layout Profile Overrides: other values per profile

Most of the time a portrait layout is the landscape one with a handful of changes: these anchors, that direction, this panel hidden. **Layout Profile Overrides** stores exactly those changes and nothing else.

Every entity has a **base profile** — the first profile of the list unless you choose another. What the scene file holds are the values of the base profile, and every profile without values of its own uses them. The overrides keep, per profile, only the fields that differ.

### Recording changes for a profile

The workflow is *pick a size, then edit*:

1. In the Game panel, pick a size that selects **another** profile than the base — *9:16 Aspect (Vertical)* for Portrait.
2. A card appears at the top of the Inspector: **Editing layout profile Portrait** — *Changes to the selected entities are kept for Portrait only. Their base profile is Landscape.*
3. Change the entity as usual — in the inspector, with the Rect tool, or through undo/redo. If the entity has no Layout Profile Overrides yet, the behaviour is added for you.
4. Switch the Game panel back to 16:9: the entity shows its base values again. Switch to 9:16: your portrait values are back.

![Editing the Portrait profile: the card at the top of the Inspector, and the Layout Profile Overrides behaviour with one tab per profile.](/tutorials/layout-profiles-recording.png)

The card has three controls:

- **Record** — on by default. Turn it off to change the base for the rest of the session even while another profile is shown; the card then reads *recording off*.
- **Revert** — drop the values of this profile on the selected entities, so they show the base again.
- **Apply To Base** — make what the selected entities show now their base values, used by every profile without values of its own.

The scene is always saved with the base values, whatever profile the Game panel shows.

### What can be overridden

The fields that make sense to change per screen shape, plus whether the entity — or any of its behaviours — is enabled. The ones you will use most:

- **RectTransform** — size, anchored position, pivot, anchors and offsets.
- **Horizontal / Vertical Layout** — **Direction**, spacing, padding and child alignment.
- **Grid Layout** — cell size, constraint count, spacing, padding and child alignment.
- **Text** — font size, auto size with its min and max, bold / italic / underline / strikethrough, horizontal and vertical alignment, outline size and color.
- **Image** — the sprite.
- **Layout Element Constraints** — min, preferred and max size, flex and *Ignore Layout*.
- **Safe Area**, **Aspect Ratio Fitter**, **Canvas Group**, **Layout Slot Content** (its order) and the main fields of scroll views, sliders and toggles.
- **The entity's enabled state** — hide a panel in one profile only.

Fields that are not on the list (a layout's fit modes, for example) always use the base value: changing them while recording changes the base.

### The inspector of the behaviour

The **Layout Profile Overrides** behaviour shows a **Base Profile** combo and one tab per profile; an eye icon marks the profile applied now. Each tab has a **Values** list with the overridden fields, written *Behaviour.Field* (`RectTransform.Size`, `HorizontalLayout.Direction`...) next to their value. Select one to edit it, or remove it with **−**. Changing the base profile moves the values around so that every profile keeps looking exactly the same.

> [!IMPORTANT]
> Overrides need at least two profiles. With one profile (or none) there is nothing to switch to, and the behaviour's inspector says *Values per layout profile need at least two profiles*.

### Direction: a row that becomes a column

Horizontal and Vertical Layout share a **Direction** field. Changing it turns one into the other while keeping every value, and script fields that pointed to the layout keep pointing to it when their type allows (`SingleDirectionLayout`, `LayoutBase` or `Behaviour`). Since Direction is an overridable field, a profile can override it: a row of panels in Landscape becomes a column in Portrait only. The inspector keeps the component's name, so it may say *Horizontal Layout* while its Direction shows *Vertical*.

## Worked example: a main menu for both orientations

Let's build a main menu that is a sidebar plus a content panel in Landscape and a stacked layout in Portrait. Everything here comes from the Hierarchy's **UI** menu with its default look.

**1. The canvas.** Create a **UI → Canvas**. In its Screen Space settings pick **Scale With Screen Size** and set **Reference** to **Layout Profile**.

**2. The structure.** Under the canvas:

```text
Canvas                      (Canvas, Reference: Layout Profile)
├── Title                   (Text)
└── Body                    (Panel + Horizontal Layout)
    ├── Menu                (Panel + Vertical Layout)
    │   ├── Play            (Button)
    │   ├── Options         (Button)
    │   └── Quit            (Button)
    └── News                (Panel + Vertical Layout)
        ├── Headline        (Text)
        └── Details         (Text)
```

- **Title** is anchored to the top, stretched horizontally.
- **Body** stretches over the rest of the canvas, with a **Horizontal Layout** (spacing 40, padding 40, child alignment *Middle Center*): Menu on the left, News on the right.
- **Menu** is 600 × 800 with a **Vertical Layout** that stacks the three 520 × 120 buttons; **News** is 1160 × 800 with another one for its two texts.

Leave the fit modes of these layouts on *None*: the panels keep the sizes you give them, and the profiles below change those sizes.

With the Game panel on **16:9 Aspect**, this is the landscape menu. It is also the base: Landscape is the first profile.

**3. The portrait values.** Switch the Game panel to **9:16 Aspect (Vertical)**. The Inspector card now reads *Editing layout profile Portrait*. Then:

- Select **Body** and change its Horizontal Layout's **Direction** to **Vertical**: Menu and News now stack.
- Select **Menu** and make it 960 × 440, then **News** and make it 960 × 1160, so both use the full width of the phone. Narrow **Headline** and **Details** to 900 the same way.
- Select **Title** and raise its **Font Size** (120 here) so it reads well on a phone.

Each of those entities now has a **Layout Profile Overrides** behaviour with a *Portrait* tab listing exactly those changes.

![The finished menu: Portrait shown in the Game panel, with the Body's overrides in the Inspector.](/tutorials/layout-profiles-portrait.png)

**4. Try it.** Flip the Game panel between 16:9 and 9:16, or press Play and drag the size picker around: the menu rearranges itself on the spot. The buttons, their *On Click* events and every script reference are the same objects in both layouts — nothing was duplicated.

## Layout Slots: moving widgets between layouts

Overrides change values in place. Sometimes the two layouts are different enough that it is simpler to build **two containers**, one per profile, and move the widgets between them. That's what **Layout Slot** and **Layout Slot Content** do.

- A **Layout Slot** marks a place of a layout with a **slot tag** (`Menu`, `News`...).
- A **Layout Slot Content** on a widget names the tag it wants. Whenever the active profile changes, the widget moves to the **active** slot of that tag — a slot whose entity is enabled in the hierarchy.
- Its **Order** sorts the widgets that share a slot: lower values come first.
- **Override Per Profile** can send the widget to another tag in a given profile.
- When no active slot has the tag, the widget goes back to the parent the scene holds it under.

The widget is the same entity the whole time, so it keeps its state, its scripts and every reference to it. Under a RectTransform it keeps its own anchors and offsets, so it lays itself out the same way in every slot.

> [!NOTE]
> If several enabled slots share a tag, the one closest to the widget in the hierarchy wins. Keep one active slot per tag per screen and you never need to think about it.

### Worked example: two layouts, one set of widgets

Same menu, different approach. Add two slot tags, **Menu** and **News**, in Project Settings → Layout Profiles, then build:

```text
Canvas
├── Widgets                     (holds the real widgets)
│   ├── MenuButtons             (Panel + Vertical Layout + Layout Slot Content: Menu)
│   │   ├── Play / Options / Quit
│   └── NewsPanel               (Panel + Layout Slot Content: News)
│       ├── Headline / Details
├── LandscapeLayout             (Panel + Horizontal Layout)
│   ├── LeftColumn              (Panel + Layout Slot: Menu)
│   └── RightColumn             (Panel + Layout Slot: News)
└── PortraitLayout              (Panel + Vertical Layout)
    ├── Top                     (Panel + Layout Slot: News)
    └── Bottom                  (Panel + Layout Slot: Menu)
```

Both layouts stretch over the canvas with a 60-pixel margin and spacing 40. The slots are plain panels with a fixed size — **LeftColumn** 600 × 960 and **RightColumn** 1160 × 960 side by side, **Top** and **Bottom** 960 × 860 one above the other. **MenuButtons** and **NewsPanel** are anchored to stretch with zero offsets, so each one fills whatever slot it lands in.

Now make each layout exist in one profile only, with the same recording workflow:

1. With the Game panel on **16:9**, disable **PortraitLayout** (uncheck it in the Inspector). This is the base, so Landscape never shows it.
2. Switch to **9:16**. Disable **LandscapeLayout** and enable **PortraitLayout**. Both changes are recorded for Portrait only.

In Landscape the buttons sit in the left column and the news on the right; in Portrait the news jumps to the top and the buttons to the bottom. The Hierarchy shows the move too: the widgets are listed under the slot that holds them. The Layout Slot Content's inspector says where the widget is right now (*Now in slot of 'RightColumn'* in Landscape, *Now in slot of 'Top'* in Portrait).

![Layout Slot Content on the news panel, which the Portrait layout put in its top slot.](/tutorials/layout-profiles-slots.png)

> [!TIP]
> Overrides and slots combine well: use slots to move whole blocks between containers, and overrides for the small tweaks inside each block.

## Helpers that follow the screen

Three behaviours adapt by themselves whenever the screen changes. None of them needs profiles, but they are at their best together with them.

| Behaviour | What it does | Fields |
|-----------|--------------|--------|
| **Safe Area** (UI → Layout) | Keeps its RectTransform inside the part of the screen free of notches, rounded corners and system bars. Put it on a child of a screen-space canvas that holds the content, and leave backgrounds outside it so they still reach the edges. | `left`, `right`, `top`, `bottom` — which edges stay clear |
| **Aspect Ratio Fitter** (UI → Layout) | Keeps its RectTransform at an aspect ratio: *Width Controls Height*, *Height Controls Width*, *Fit In Parent* (as large as possible inside the parent) or *Envelope Parent* (covers the parent, cropping the rest). | `aspectMode`, `aspectRatio` (16:9 is 1.78, a square is 1) |
| **Camera Fit** (on a Camera) | Sets the camera's size while the game runs so a world area stays visible whatever the shape of the screen: *Fit* shows the whole area and more on the side with room left, *Fill* covers the screen and cuts the side that does not fit, *Width* / *Height* keep only that side. Pixel-perfect cameras are left alone. | `fitMode`, `area` (world units), `margin` |

![Safe Area and Aspect Ratio Fitter in the Inspector.](/tutorials/layout-profiles-helpers.png)

## Scripting

Everything above works without code, but scripts can read and drive it. The profile API lives in `Window`:

| Function | Returns |
|----------|---------|
| `Window::GetLayoutProfile()` | Name of the active profile (empty without profiles). |
| `Window::GetPreviousLayoutProfile()` | Name of the profile before the last change. |
| `Window::IsLayoutProfile(name)` | Whether that profile is active. |
| `Window::GetLayoutProfiles()` | Every profile name, in priority order. |
| `Window::GetLayoutSlotTags()` | Every slot tag name. |
| `Window::GetAspect()` | The width ÷ height the profile is picked from. |
| `Window::GetPixelDensity()` | Pixels per point of the screen. |
| `Window::GetDeviceOrientation()` | A `DeviceOrientation` (`LANDSCAPE_LEFT`, `LANDSCAPE_RIGHT`, `PORTRAIT`, `PORTRAIT_UPSIDE_DOWN`). |
| `Window::GetSafeArea()` | The safe area as a `Rectf`. |
| `Window::SetAllowedLayoutProfiles(names)` / `ClearAllowedLayoutProfiles()` | Narrow the profiles in use, or go back to the scene's own list. |

### Reacting to a profile change

Any `CometBehaviour` can implement `OnLayoutProfileChanged`; it's called whenever the active profile changes:

```angelscript
using namespace CometEngine;

class ProfileLabel : CometBehaviour
{
    void Start()
    {
        Debug::Log("Starting in " + Window::GetLayoutProfile());
    }

    void OnLayoutProfileChanged(const string&in profile, const string&in previous)
    {
        Debug::Log("Layout changed from " + previous + " to " + profile);

        // Show a "Rotate your device" hint only in Portrait.
        Entity hint = Entity::Find("RotateHint");
        if (hint !is null)
        {
            hint.enabled = profile == "Portrait";
        }
    }
}
```

Code that isn't a behaviour can subscribe to the global `Window::onLayoutProfileChanged` (and `Window::onSafeAreaChanged`) delegates instead.

### Locking a scene to one orientation from code

```angelscript
using namespace CometEngine;

class MatchStarter : CometBehaviour
{
    void Start()
    {
        // During the match, landscape only.
        array<string> allowed = { "Landscape" };
        Window::SetAllowedLayoutProfiles(allowed);
    }

    void OnDestroy()
    {
        // Back to the profiles the next scene allows.
        Window::ClearAllowedLayoutProfiles();
    }
}
```

### Slots and overrides from code

```angelscript
using namespace CometEngine;
using namespace CometEngine::UI;

class ShopLayout : CometBehaviour
{
    void Start()
    {
        LayoutSlotContent cart = LayoutSlotContent::Get(Entity::Find("CartPanel"));

        // In Portrait, put the cart in the "Header" slot instead of its default one.
        cart.SetProfileSlot("Portrait", "Header");
        Debug::Log("Cart is now in: " + cart.currentSlotId);

        LayoutProfileOverrides overrides = LayoutProfileOverrides::Get(entity);
        if (overrides !is null && overrides.HasOverrides("Portrait"))
        {
            Debug::Log("This panel changes in Portrait; base is " + overrides.baseProfile);
        }
    }
}
```

If a script changes a field that a profile also overrides, call `overrides.Apply()` afterwards: it writes the base values back and applies the active profile's values again. Likewise `LayoutSlotContent.Resolve()` moves a widget to the slot it belongs in right now, for instance after a script enabled or disabled a layout.

## Tips

- **Design the base first.** Build the whole screen in the first profile, then switch the Game panel and record only the differences. The fewer overrides, the easier the screen is to maintain.
- **Prefer anchors to positions.** A well-anchored RectTransform already survives aspect changes inside one profile; profiles are for the changes anchors can't express.
- **Keep the Record card in mind.** If you meant to change the base, switch the Game panel back to a base-profile size or turn **Record** off first.
- **Profiles are picked from the game area**, not from the physical screen — a desktop window resized to a tall shape gets the Portrait layout too.

## Where to go next

Wire the menu's buttons to real gameplay in [Building User Interfaces](/tutorials/ui-system), or get it onto a phone with [Exporting Builds & Shipping Patches](/tutorials/build-and-patches).

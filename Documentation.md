# Orion Library

The [classic-mobile branch](https://github.com/alfhans988/Orion/tree/classic-mobile) keeps Orion’s original dark-gray window and sidebar. Touch support turns on automatically when the library loads on a touch-enabled device.

[View the source](https://github.com/alfhans988/Orion/blob/classic-mobile/source) · [Raw source](https://raw.githubusercontent.com/alfhans988/Orion/classic-mobile/source) · [3D viewports](#3d-viewports) · [Windows](#multiple-windows) · [Sidebar](#collapsible-sidebar) · [Mobile controls](#mobile-controls) · [Search](#universal-search)

## Booting the Library

### Updating an existing script

If your script already uses the legacy loader, replace its first Orion line with the one below. Use it only in a runtime that supports both functions. It downloads and runs the current code from this branch.

```lua
local OrionLib = loadstring(game:HttpGet("https://raw.githubusercontent.com/alfhans988/Orion/classic-mobile/source"))()
```

For a Roblox Studio LocalScript, use the module setup below.

### Roblox Studio quick start

1. In **StarterPlayer → StarterPlayerScripts**, create a **ModuleScript** named `Orion`. Replace its contents with the [raw source](https://raw.githubusercontent.com/alfhans988/Orion/classic-mobile/source).
2. Create a **LocalScript** beside it and paste the complete example below.
3. Press **Play** on desktop or select a phone or tablet in Studio’s [Device Simulator](https://create.roblox.com/docs/studio/device-simulator). Orion uses the local player’s `PlayerGui` on desktop and touch devices. Viewports accept mouse and touch input on the same device.

```lua
local OrionLib = require(script.Parent:WaitForChild("Orion"))

local Window = OrionLib:MakeWindow({
    Name = "Orion",
    IntroEnabled = false,
    SaveConfig = false
})
local Tab = Window:MakeTab({Name = "General"})
local Status = Tab:AddLabel("Volume")
Tab:AddSlider({
    Name = "Volume",
    Min = 0,
    Max = 100,
    Default = 50,
    Increment = 1,
    ValueName = "%",
    Callback = function(value)
        Status:Set("Volume " .. value .. "%")
    end
})

OrionLib:Init()
```

Tap the slider near the right edge. The label should change from **Volume 50%** to a higher value. This example updates the label only.

## Icons

Orion loads the [Fluent icon list](https://raw.githubusercontent.com/dawid-scripts/Fluent/refs/heads/master/src/Icons.lua) before creating the interface. The HTTP-enabled loader waits up to three seconds for the list. Native Roblox clients and the standalone demo use a bundled copy of all 818 names. The same copy covers unavailable requests and missing entries.

Use `Icon = "lucide-home"` or `Icon = "home"` on a tab, window, button or viewport. Use `IntroIcon = "lucide-star"` for the opening logo and `Image = "lucide-bell"` for a notification. Existing asset IDs still work. Roblox loads the individual images as needed.

## Mobile controls

Windows start at 615 × 344 when space allows. Orion fits each window inside the safe area and narrows its sidebar on smaller screens. On rotation, untouched windows recenter with a small offset between them. Windows you moved or resized keep their preferred bounds wherever they fit.

| Action | Touch gesture |
| --- | --- |
| Move or resize | Drag the title area to move a window. Drag the diagonal grip in the bottom-right corner to resize it. |
| Switch windows | Tap an exposed part of a window or use the overlapping squares beside search. |
| Collapse or expand the sidebar | Tap the panel icon at the top left. Hold a collapsed tab icon to see its name. |
| Minimize or restore | Tap the minus button, then tap the restore icon in the same spot. |
| Hide or reopen | Tap **×**. Choose the window from the window switcher. When all windows are hidden, tap **Open** followed by the window name at the top of the screen. |
| Navigate | Tap a tab. Swipe vertically in the sidebar or the current page to scroll each one independently. |
| Use a slider | Tap the track to jump to a value or drag sideways to adjust it. Start with a vertical swipe to scroll the page without changing the value. |
| Pick a color | Tap the row to expand it. Drag the vertical hue strip, then drag inside the color square to adjust saturation and brightness. |
| Enter text | Tap the row to focus the field. The window shifts to keep it above the on-screen keyboard. Press Return or tap away to submit. |
| Run a shortcut | Tap the keybind row once, or press and hold it when `Hold = true`. A touch leaves the assigned key unchanged. |

## Profile avatar

Click or tap your **picture in the bottom-left corner**, or search for **Avatar**. Every window includes a 3D preview beside your account details on wide screens and above them on narrow screens. Tap the picture again to return to the previous tab.

Drag the avatar to rotate it. Pinch or use the mouse wheel to zoom. Double-tap or double-click to reset the view. The four corners button opens fullscreen. Start a swipe outside the preview to scroll through the profile.

The preview follows your current in-game character. It refreshes when you respawn or change clothing, accessories, body colors or body shape. Changes made in the Roblox avatar editor appear once the experience applies them to your character. Equipped tools stay out of the preview.

## Smooth scrolling

Use the mouse wheel or swipe to scroll a tab, the sidebar, your profile, search results, or an open dropdown. The wheel eases to a stop. Touch keeps its native momentum, and you can grab the list to stop it.

Rows fade near the top and bottom to show where more content is available. The center keeps its original appearance. At the start or end, the fade clears on that side so you can read the first or last row. Short lists stay fully visible.

## Universal search

Tap the magnifying glass beside the minimize button or press **Ctrl + K**. Search covers the active window. Type part of a name, a control type, or words from different levels of a path. For example, `display color` can find `Options → Display → Text color`. Exact names appear first. Search also recognizes common typos and aliases such as `switch` for a toggle.

Select a result to open its tab, expand its parent sections, and scroll to the highlighted control. A search for a dropdown option takes you to the dropdown and keeps its current selection. Each control appears once. The path distinguishes controls that share a name.

| Action | How to do it |
| --- | --- |
| Browse matches | Swipe, scroll, or use **↑** and **↓**. |
| Go to a match | Tap or click the row, or press **Enter**. |
| Clear the query | Tap **×** while the search field contains text. |
| Close search | Tap the magnifying glass again, tap **×** in an empty field, or press **Esc**. |

Orion indexes each window as you build it. You can add `Keywords` as a string or a list of strings to tab, section, and control configuration tables. Search uses names, keywords, paragraph text, and dropdown options. Textbox input and profile values stay out of the index.

## Usage Analytics

Orion disables usage analytics in Studio. In other supported environments it can load the SIA analytics client. See the [Sirius privacy information](https://sirius.menu/privacy). If your runtime provides `getgenv`, you can disable analytics before loading Orion.

```lua
getgenv().ORION_ANALYTICS = false
```

## Creating a Window

The examples below build on each other. Start with one of the loading methods above. If you used the Studio quick start, keep its `require` line and replace the rest with the examples you want. Call `OrionLib:Init()` once after adding your controls.

```lua
local Window = OrionLib:MakeWindow({
    Name = "Orion",
    HidePremium = false,
    ShowIcon = true,
    Icon = "rbxassetid://8834748103",
    IntroEnabled = false,
    IntroText = "Orion",
    IntroIcon = "rbxassetid://8834748103",
    SaveConfig = false,
    ConfigFolder = "OrionTest",
    CloseCallback = function()
        print("Window hidden")
    end
})
```

- `Name` sets the title, the default window ID, and the mobile reopen button text.
- `ShowIcon` displays `Icon` beside the title. `HidePremium` adjusts the profile label layout.
- `IntroEnabled` controls the introductory logo and text. Set `IntroText` and `IntroIcon` to customize them. Windows still scale and fade into view when the intro is disabled.
- `CloseCallback` runs when the close button hides the window.
- `SaveConfig` and `ConfigFolder` control [file-based settings](#saving-settings).

## Multiple windows

Load Orion **once**. Call `OrionLib:MakeWindow` for each window, then add tabs to the handle it returns. Loading the library again replaces the running interface.

To try two windows, put this after the first `Window` declaration above and before `OrionLib:Init()`.

```lua
local Tools = OrionLib:MakeWindow({
    Name = "Tools",
    IntroEnabled = false,
    SidebarCollapsed = true
})
local Quick = Tools:MakeTab({Name = "Quick actions", Icon = "rbxassetid://4483345998"})
Quick:AddButton({
    Name = "Show Orion",
    Callback = function()
        Window:Focus()
    end
})
local Preferences = Tools:MakeTab({Name = "Preferences"})
Preferences:AddToggle({Name = "Show tips", Default = true, Flag = "showTips"})
```

Click or tap a window to bring it to the front. When there are two or more windows, the **overlapping squares** icon opens a scrollable list. Select a window to bring it forward, even if it is covered, minimized, or closed. With all windows closed, **Right Shift** reopens the most recently closed window. Each additional press reopens one more.

Each window keeps its own position, size, sidebar, active tab, scroll positions, profile, search index, and controls for the current session. Keyboard shortcuts and keybinds go to the focused window. Closing with **×** keeps the window available for restoration and calls its `CloseCallback` once.

| Call | Effect |
| --- | --- |
| `Tools:Focus()` | Bring Tools to the front and restore it if needed. |
| `Tools:Minimize()` | Shrink Tools to its title bar. The bar can still be dragged. |
| `Tools:Restore()` | Reopen or expand Tools with its previous size and controls. |
| `Tools:Close()` | Hide just Tools. |
| `Tools.Flags.showTips.Value` | Read the toggle in Tools, even if another window uses the same flag. |

By default, calling `MakeWindow` again with the same name returns and focuses the existing handle. Add tabs once, then use `:Focus()` to return to them. Give windows different `Id` strings to reuse a title, or set `AllowDuplicate = true` to request a separate instance with an automatically numbered ID. Read the assigned ID through `Tools.Id`.

## Collapsible sidebar

Click or tap the **panel icon at the top left** to switch modes. Expanded is the default. Set `SidebarCollapsed = true` in `MakeWindow` to start in icon-only mode. The selected tab keeps its indicator, and a tab with no icon shows its initial. Hover over an icon or hold it for about half a second on a touchscreen to read its name without selecting it. The profile picture stays in the footer.

Use `Window:SetSidebarCollapsed(true)` to collapse, `Window:SetSidebarCollapsed(false)` to expand, and `Window:IsSidebarCollapsed()` to check the current mode.

## Creating a Tab

```lua
local Tab = Window:MakeTab({
    Name = "General",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})
```

Keep `PremiumOnly = false` for an interactive tab. Setting it to `true` disables the tab’s controls in this version.

## Creating a Section

```lua
local Section = Tab:AddSection({Name = "Preferences"})
```

Use `Section` in place of `Tab` in any control example to group it under the section heading.

To nest a section, call `Section:AddSection(...)`. Set `Collapsible = true` to make its heading interactive or `Collapsed = true` to start it closed. Call `Section:SetCollapsed(true)` or `Section:SetCollapsed(false)` to close or open it from code. By default, sections stay expanded and look the same as before.

## 3D viewports

Use `Tab:Viewport(options)` or `Section:Viewport(options)` after creating a tab. `:AddViewport(options)` is an alias. A preview owns one camera and one `WorldModel`. It never changes the game camera. Start with a Part that is outside Workspace.

```luau
local sample = Instance.new("Part")
sample.Anchored = true
sample.Size = Vector3.new(4, 2, 3)
sample.Color = Color3.fromRGB(90, 164, 235)
sample.CFrame = CFrame.new(150, 10, -80)

local preview = Tab:Viewport({
    Title = "Blue block",
    Object = sample,
    Height = 220,
    ShowInteractionHints = true,
    ShowZoomButtons = true,
    ShowAutoRotateButton = true,
    AutoRotate = true,
    AutoRotateSpeed = 18
})
```

The block starts centered even though it sits far from the world origin. The four corners button opens fullscreen. Use **×** or **Esc** to return to the original camera angle, zoom and page position.

| Action | Mouse | Touch |
| --- | --- | --- |
| Orbit | Drag with the left button | Drag one finger |
| Zoom | Scroll over the object | Pinch or spread two fingers |
| Pan | Drag with the right or middle button | Move both fingers together |
| Reset | Double-click | Double-tap |
| Scroll the tab | Scroll outside the preview surface | Swipe from the title, hint or surrounding page |

Search by title, description, `Keywords`, or terms such as `viewport`, `3D`, and `model`. Selecting a result opens its tab and sections and scrolls to the preview. It leaves the camera and object alone. The viewport uses the same theme as the rest of the window.

### Models, characters and multiple views

Place this after the block example and the `Section` declaration above. The second preview has an independent camera. Both views can use the same input instances.

```luau
local assembly = Instance.new("Model")
local base = sample:Clone()
base.CFrame = CFrame.new(0, 0, 0)
base.Parent = assembly
local top = base:Clone()
top.Size = Vector3.new(2, 1, 2)
top.CFrame = CFrame.new(0, 1.5, 0)
top.Parent = assembly

local detail = Section:Viewport({
    Title = "Assembly",
    Object = assembly,
    Height = "Auto", AspectRatio = 1.6, MinHeight = 175, MaxHeight = 320,
    CameraRotation = Vector3.new(-18, 30, 0),
    FieldOfView = 35,
    Ambient = Color3.fromRGB(175, 186, 210),
    LightColor = Color3.fromRGB(255, 239, 215),
    LightDirection = Vector3.new(-1, -1, -1),
    BackgroundGradient = ColorSequence.new(Color3.fromRGB(38, 46, 60), Color3.fromRGB(24, 25, 30)),
    ObjectFade = true,
    ShowInteractionHints = true,
    OnCameraReset = function(view)
        print(view.TitleLabel.Text, "camera reset")
    end
})

local player = game:GetService("Players").LocalPlayer
Section:AddButton({Name = "Show character", Callback = function()
    if player.Character then
        detail:SetObject(player.Character)
        detail:SetTitle("Character")
    end
end})
Section:AddButton({Name = "Show assembly", Callback = function()
    detail:SetObject(assembly)
    detail:SetTitle("Assembly")
end})
```

Use a Part, MeshPart, Model, Accessory, Tool, R6 or R15 character, or NPC with visible parts. Provide an array through `Objects` for a group. Orion keeps their relative positions and frames their combined bounds. Duplicate references appear once. Supply `Object` and `Objects` together to put the single object first.

By default, Orion displays copies with scripts and sounds removed. It can rebuild a non-archivable character from its archivable children and reconnect limb joints. Objects with no copyable geometry show the empty state. If every replacement is invalid, Orion keeps the current preview. Changes to an original need a call to `:Refresh()`. Changes to the displayed copies can update the bounds automatically.

Use `CloneObject = false` only for a detached, script-free and sound-free instance you own. Orion temporarily parents it under the preview and detaches it on removal. Keep cloning enabled for live characters, shared objects and animations. Keep the originals available while you might refresh or reopen a window.

### Viewport options

All options are optional. Distances and positions use studs. Angles and field of view use degrees. Times use seconds.

| Group | Options and defaults |
| --- | --- |
| Content | `Title` or `Name`, `Description`, `Icon` (asset ID or image string), `Label`, `Keywords`, `Object`, `Objects`, `Animation`. `Visible`, `CloneObject`, `Interactive` and `PreserveState` default to true. |
| Size | `Width = "Auto"` fills the available width. Height defaults to 200 px or becomes automatic when you supply `AspectRatio`. Use a pixel count above 1, a fraction from 0 to 1, a `UDim`, or `"Auto"`. Fractional height uses the page height. Automatic height uses width divided by `AspectRatio` (1.6). The whole card includes the title and hints. |
| Bounds | `MinWidth = 100`, `MaxWidth = 4096`, `MinHeight = 100`, `MaxHeight = 1200`. The available page width takes priority. `AutoResize = true` adjusts framing when the aspect changes. |
| Camera | `AutoFocus = true` (alias `Focused`), `Padding = 1.08`, `FieldOfView = 40`, `CameraRotation = Vector3.new(-12, 25, 0)` in pitch, yaw, roll order. Optional `Camera`, `CameraPosition`, `FocusPoint` and `CameraDistance` override automatic framing. A supplied camera is read as a starting pose. |
| Limits | `MinZoom = 0.25`, `MaxZoom = 5`. A zoom of 1 represents the starting distance. Higher values move closer. `MinDistance = 0.15`, `MaxDistance = 100000000`. Near-plane clearance takes priority over a conflicting distance. `MinVerticalAngle = -85`, `MaxVerticalAngle = 85`. Horizontal orbit is unrestricted by default. Set `MinHorizontalAngle` and `MaxHorizontalAngle` to constrain it. |
| Lighting | `Ambient` defaults to RGB (175, 175, 175). `LightColor` and `ImageColor` default to white. `LightDirection` defaults to (-1, -1, -1). `ImageTransparency = 0` controls the rendered image separately from the card. |
| Card | `BackgroundColor`, `BackgroundGradient` (a `ColorSequence`), `BackgroundTransparency = 0`, `BorderColor`, `BorderThickness = 1`, `CornerRadius = 5`. Set background transparency to 1 for a transparent card. Explicit colors override theme defaults. |
| Text | `ShowTitle`, `ShowDescription`, `ShowLoadingIndicator` and `ShowEmptyState` default to true. `ShowInteractionHints` defaults to false. Customize `LoadingText`, `EmptyText`, `MouseHint` and `TouchHint`. Loading text appears while eligible assets preload. |
| Controls | `ShowControls`, `ShowResetButton`, `ShowFullscreenButton`, `Fullscreen` and `MobileFullscreen` default to true. Enable `ShowZoomButtons` or `ShowAutoRotateButton` for more controls. `ControlsPosition` accepts `BottomRight` (default), `BottomLeft`, `TopRight` or `TopLeft`. `ControlsSize = 32` uses at least 40 px on touch screens when space allows. |
| Movement | `RotationSensitivity = 0.32` degrees per pixel, `ZoomSensitivity = 0.14`, `PanSensitivity = 1`. `InvertX` and `InvertY` default to false. `Interactive = false` releases gesture handling to the page. Set `ShowControls = false` as well for a display-only card. |
| Mouse | `MouseSupport`, `MouseRotation`, `MouseZoom`, `ScrollWheelZoom`, `MousePan` and `DoubleClickReset` default to true. `MouseSensitivity = 1`, `MouseMovementThreshold = 3` px. |
| Touch | `MobileSupport`, `TouchRotation`, `PinchToZoom`, `TwoFingerPan`, `DoubleTapReset` and `TouchInertia` default to true. `TouchSensitivity`, `TouchRotationSpeed`, `PinchSensitivity` and `TouchPanSensitivity` default to 1. `TouchMovementThreshold = 6` px. `TouchInertiaStrength = 0.75`. `InvertTouchX` and `InvertTouchY` reverse the corresponding global setting for touch. |
| Motion | `AnimationsEnabled`, `SmoothRotation`, `SmoothZoom`, `SmoothPan` and `RotationInertia` default to true. `AnimationSpeed = 1`, `InertiaStrength = 0.7`, `Damping = 7`. Enable `ObjectFade` for fading replacements. Enable `ReducedMotion` for immediate changes or `LowPerformance` for a 30 Hz camera update cap and immediate fullscreen transitions. |
| Spin | `AutoRotate = false`, `AutoRotateSpeed = 24` degrees per second, `AutoRotateDirection = 1` (use -1 to reverse), `AutoRotateDelay = 2` after manual input. Set `ResumeAutoRotate = false` to stop spinning after manual input. |

Set `OrionLib.AnimationsEnabled = false` before creating previews to turn off viewport camera easing, inertia, rotation and UI transitions. Register a palette in `OrionLib.Themes`, then call `OrionLib:SetTheme(name)`. Unspecified colors inherit the default palette.

### Viewport methods

Call these methods on the handle returned by `:Viewport()`. Each method uses the colon syntax, such as `preview:SetZoom(1.25)`.

| Purpose | Methods |
| --- | --- |
| Objects | `SetObject(instance)`, `AddObject(instance)`, `SetObjects(array)`, `RemoveObject(sourceOrCopyOrIndex)`, `GetObject()`, `GetObjects()`, `ClearObjects()`, `Refresh()`. Getters return displayed instances. With `ObjectFade`, the new copies become available at the fade midpoint. |
| Pose | `SetCamera(camera)`, `GetCamera()`, `SetCameraPosition(vector)`, `SetCameraRotation(vector)`, `SetFocusPoint(vector)`, `SetFieldOfView(degrees)`, `Rotate(yawDelta, pitchDelta)`, `Pan(right, up)`. |
| Framing | `SetZoom(factor)`, `GetZoom()`, `SetZoomLimits(min, max)`, `Focus(instant)`, `ResetCamera(instant)`. Focus fits all objects and keeps the current angles. Reset returns to the configured pose. Pass true to skip easing. |
| Camera memory | `SaveCameraState()` returns a table of target values. `RestoreCameraState(state)` applies it immediately. Pass false as the second argument to animate the return. |
| Input | `SetInteractive(bool)`, `SetMobileSupport(bool)`, `SetMouseSupport(bool)`, `SetPinchToZoom(bool)`, `SetTwoFingerPan(bool)`, `SetRotationSensitivity(value)`, `SetZoomSensitivity(value)`, `SetTouchSensitivity(value)`. |
| Motion | `SetAutoRotate(bool)`, `SetAutoRotateSpeed(degreesPerSecond)`, `PlayAnimation(animationOrId, index, looped, speed)`, `StopAnimation()`. The animation method targets a cloned rig with a Humanoid or AnimationController, defaults to the first object, loops at 1× and returns the track on success. Use a compatible animation your experience can play. |
| Appearance | `SetTitle(text)`, `SetDescription(text)`, `SetBackgroundColor(color)`, `SetBackgroundTransparency(value)`, `SetAmbient(color)`, `SetLightColor(color)`, `SetLightDirection(vector)`, `SetControlsVisible(bool)`. |
| Layout | `SetHeight(height)`, `SetWidth(width)`, `SetSize(UDim2OrVector2)`, `SetVisible(bool)`, `Show()`, `Hide()`. |
| Lifecycle | `Pause()`, `Resume()`, `EnterFullscreen()`, `ExitFullscreen()`, `ToggleFullscreen()`, `IsFullscreen()`, `Destroy()`. Destroy permanently removes this component and its search entry. Repeated calls are safe. |

Access the native objects through `ViewportFrame`, `Camera`, `WorldModel`, `Container`, `Card`, `Surface`, `Background`, `Buttons`, `TitleLabel` and `DescriptionLabel` on the returned handle. Use the camera methods for changes that should survive the next orbit update.

Changing tabs, collapsing a section, scrolling out of view and minimizing a window suspend preview motion. Fullscreen reuses the same scene. Closing a window releases the camera and copies. Reopening rebuilds them from the retained sources and restores the camera state. Read the handle again after reopening to get the new native instances.

### Viewport callbacks

Pass functions in the options table. Each receives the viewport handle first, followed by the values below. Orion defers callbacks and catches failures. Keep camera change handlers short because they can run on every moving frame.

| Callback | Additional arguments |
| --- | --- |
| `OnObjectAdded`, `OnObjectRemoved` | Displayed instance and original source. The removed copy may already be destroyed. |
| `OnObjectChanged` | Array of displayed instances |
| `OnRotationChanged` | Yaw, pitch, roll in degrees |
| `OnZoomChanged`, `OnPanChanged`, `OnCameraChanged` | Zoom factor, pan vector or preview camera, respectively |
| `OnInteractionStarted`, `OnInteractionEnded` | Input type on start and a cancellation flag on end |
| `OnTouchStarted`, `OnTouchEnded` | Touch input, plus a cancellation flag on end |
| `OnAutoRotateChanged`, `OnVisibilityChanged` | New boolean value |
| `OnFullscreenEntered`, `OnFullscreenExited`, `OnCameraReset`, `OnDestroyed` | Handle only |

## Notifying the user

```lua
OrionLib:MakeNotification({
    Name = "Ready",
    Content = "Your preferences are ready.",
    Image = "rbxassetid://4483345998",
    Time = 5
})
```

`Name` sets the title. `Time` is measured in seconds.

## Creating a Button

```lua
local Button = Tab:AddButton({
    Name = "Preview",
    Callback = function()
        print("Preview pressed")
    end
})
Button:Set("Preview settings")
```

## Creating a Checkbox toggle

```lua
local Toggle = Tab:AddToggle({
    Name = "Show alerts",
    Default = false,
    Callback = function(enabled)
        print("Alerts", enabled)
    end
})
Toggle:Set(true)
```

Toggles, sliders, color pickers and dropdowns with a valid default call their callbacks during creation. Use the callback argument for the initial value.

## Creating a Color Picker

```lua
local ColorPicker = Tab:AddColorpicker({
    Name = "Accent",
    Default = Color3.fromRGB(255, 0, 0),
    Callback = function(color)
        print(color)
    end
})
ColorPicker:Set(Color3.fromRGB(255, 255, 255))
```

## Creating a Slider

```lua
local Slider = Tab:AddSlider({
    Name = "Volume",
    Min = 0,
    Max = 100,
    Default = 50,
    Color = Color3.fromRGB(9, 149, 98),
    Increment = 5,
    ValueName = "%",
    Callback = function(value)
        print(value)
    end
})
Slider:Set(75)
```

Use a positive `Increment` to set the step size. `ValueName` adds a suffix to the displayed number.

## Creating a Label

```lua
local Label = Tab:AddLabel("Status")
Label:Set("Ready")
```

## Creating a Paragraph

```lua
local Paragraph = Tab:AddParagraph("Volume", "Tap the slider to set a value.")
Paragraph:Set("Volume", "Swipe vertically to scroll the page.")
```

Pass a single string to `Paragraph:Set()` to update only the body.

## Creating an Adaptive Input

```lua
Tab:AddTextbox({
    Name = "Display name",
    Default = "",
    TextDisappear = true,
    Callback = function(text)
        print(text)
    end
})
```

The callback receives the text when the field loses focus. With `TextDisappear = true`, the field clears after the callback returns.

## Creating a Keybind

```lua
local Bind = Tab:AddBind({
    Name = "Preview",
    Default = Enum.KeyCode.E,
    Hold = false,
    Callback = function()
        print("Preview")
    end
})
Bind:Set(Enum.KeyCode.P)
```

After `Bind:Set()`, pressing **P** or tapping the row runs the callback. To receive a press and release instead, set `Hold = true`.

```lua
Tab:AddBind({
    Name = "Hold to preview",
    Default = Enum.KeyCode.H,
    Hold = true,
    Callback = function(pressed)
        print(pressed and "Preview started" or "Preview ended")
    end
})
```

A held shortcut sends `true` on press and `false` on release or touch cancellation.

## Creating a Dropdown menu

```lua
local Dropdown = Tab:AddDropdown({
    Name = "Size",
    Default = "Small",
    Options = {"Small", "Medium"},
    Callback = function(choice)
        print(choice)
    end
})
Dropdown:Refresh({"Large"}, false)
Dropdown:Set("Large")
```

Use `false` to append new choices and `true` to replace the list. After replacing the choices, select a value from the new list.

```lua
Dropdown:Refresh({"Compact", "Wide"}, true)
Dropdown:Set("Compact")
```

## How flags work

A unique `Flag` lets you read a control through `Window.Flags`. Toggles, sliders, dropdowns, binds and color pickers support flags. The original `OrionLib.Flags` lookup still works and refers to the first window that registered that flag. Use the window handle when names repeat.

```lua
Tab:AddToggle({
    Name = "Show tips",
    Default = true,
    Flag = "showTips",
    Save = true
})
print(Window.Flags["showTips"].Value)
```

## Saving settings

Flags work in memory with `SaveConfig = false`. Keep this setting in a standard Studio LocalScript because the original file-based configuration needs external file APIs.

In a runtime that supplies those APIs, set `SaveConfig = true` and `ConfigFolder` on the window. Give each saved control a unique `Flag` within its window and set `Save = true`. A single window without an explicit ID keeps the original game ID filename. If several windows share a folder, give each a stable `Id` so their files stay separate even if the creation order changes. Explicit IDs and additional windows sharing a filename get an encoded suffix.

## Finishing your script

Call this after registering the controls so Orion can apply saved values to the matching flags.

```lua
OrionLib:Init()
```

## Destroying the Interface

This removes **all windows**. To hide one temporarily, use its close button or `Window:Close()`.

```lua
OrionLib:Destroy()
```

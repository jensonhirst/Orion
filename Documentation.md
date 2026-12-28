# Orion Library

The [classic-mobile branch](https://github.com/alfhans988/Orion/tree/classic-mobile) keeps Orion’s original dark-gray window and sidebar. Touch support turns on automatically when the library loads on a touch-enabled device.

[View the source](https://github.com/alfhans988/Orion/blob/classic-mobile/source) · [Raw source](https://raw.githubusercontent.com/alfhans988/Orion/classic-mobile/source) · [Mobile controls](#mobile-controls) · [Search](#universal-search)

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
3. In Studio’s [Device Simulator](https://create.roblox.com/docs/studio/device-simulator), select a touch-enabled phone or tablet before pressing **Play**. Orion checks `TouchEnabled` once at startup. On touch devices it uses `PlayerGui`. The original desktop path uses `CoreGui` and can fail in a standard desktop playtest.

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

## Mobile controls

The window uses its original 615 × 344 size when it fits. On smaller screens it narrows the sidebar and fits the window inside the safe area. Rotating the device recenters the window.

| Action | Touch gesture |
| --- | --- |
| Move the window | Drag the title bar away from the minimize and close buttons. |
| Minimize or restore | Tap the minus button, then tap the restore icon in the same spot. |
| Hide or reopen | Tap **×**, then tap **Open Orion** at the top of the screen. The button uses your window name. A keyboard can also reopen it with **Right Shift**. |
| Navigate | Tap a tab. Swipe vertically in the sidebar or the current page to scroll each one independently. |
| Use a slider | Tap the track to jump to a value or drag sideways to adjust it. Start with a vertical swipe to scroll the page without changing the value. |
| Pick a color | Tap the row to expand it. Drag the vertical hue strip, then drag inside the color square to adjust saturation and brightness. |
| Enter text | Tap the row to focus the field. The window shifts to keep it above the on-screen keyboard. Press Return or tap away to submit. |
| Run a shortcut | Tap the keybind row once, or press and hold it when `Hold = true`. A touch leaves the assigned key unchanged. |

## Smooth scrolling

Use the mouse wheel or swipe to scroll a tab, the sidebar, your profile, search results, or an open dropdown. The wheel eases to a stop. Touch keeps its native momentum, and you can grab the list to stop it.

Rows fade near the top and bottom to show where more content is available. The center keeps its original appearance. At the start or end, the fade clears on that side so you can read the first or last row. Short lists stay fully visible.

## Universal search

Tap the magnifying glass beside the minimize button or press **Ctrl + K**. Type part of a name, a control type, or words from different levels of a path. For example, `display color` can find `Options → Display → Text color`. Exact names appear first. Search also recognizes common typos and aliases such as `switch` for a toggle.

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

- `Name` sets the title and the mobile reopen button text.
- `ShowIcon` displays `Icon` beside the title. `HidePremium` adjusts the profile label layout.
- `IntroEnabled` controls the opening animation. Set `IntroText` and `IntroIcon` to customize it.
- `CloseCallback` runs when the close button hides the window.
- `SaveConfig` and `ConfigFolder` control [file-based settings](#saving-settings).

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

A unique `Flag` lets you read a control through `OrionLib.Flags`. Toggles, sliders, dropdowns, binds and color pickers support flags.

```lua
Tab:AddToggle({
    Name = "Show tips",
    Default = true,
    Flag = "showTips",
    Save = true
})
print(OrionLib.Flags["showTips"].Value)
```

## Saving settings

Flags work in memory with `SaveConfig = false`. Keep this setting in a standard Studio LocalScript because the original file-based configuration needs external file APIs.

In a runtime that supplies those APIs, set `SaveConfig = true` and `ConfigFolder` on the window. Give each saved control a unique `Flag` and set `Save = true`. Orion uses the game ID as the configuration filename.

## Finishing your script

Call this after registering the controls so Orion can apply saved values to the matching flags.

```lua
OrionLib:Init()
```

## Destroying the Interface

Call this only when you want to remove the interface. To hide it temporarily, use the close button.

```lua
OrionLib:Destroy()
```

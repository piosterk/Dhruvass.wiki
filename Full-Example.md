```lua
local Dhruvass = loadstring(game:HttpGet("https://raw.githubusercontent.com/piosterk/Dhruvass/main/obfuscated.lua"))()
local Loaded = Dhruvass:Load({
	RemoveLastSession = true, -- For debugging
	KeySystem = {
		Changelog = "• I got bitches!!!",
		IsRequired = true, -- Is it?
		Keys = {
			"Dhruv",
			"PokeSterk",
			"Github",
		}
	}
})

local ExampleWindow = Loaded:Window({
	Title = "Dhruvass Library",
	Description = "Example Window",
	User = {
		Username = game.Players.LocalPlayer.Name,
		Membership = "Tester"
	}
})

local ExampleWindow = Loaded:Window({
	Title = "Dhruvass Library",
	Description = "Example Window",
	User = {
		Username = game.Players.LocalPlayer.Name,
		Membership = "Tester"
	}
})

local ExampleTab = ExampleWindow:Tab({
	Title = "Tab",
	Description = "Example",
        Image = "rbxassetid://0" -- Image Id
})

local ExampleSection = ExampleTab:Section({
	Title = "Elements",
	Side = 1 -- 1 = Left, 2 = Right
})

ExampleSection:Button({
	Text = "I'm a button!",
	Callback = function()
		print("Button Clicked!")
	end
})

ExampleSection:Label({
	Text = "I'm a label!",
})

ExampleSection:Checkbox({
	Text = "I'm a checkbox!",
	Default = false,
	Callback = print
})

ExampleSection:Slider({
	Text = "I'm a slider!",
	Default = 0,
	Minimum = 0,
	Maximum = 100,
	Callback = print
})

ExampleSection:Dropdown({
	Text = "I'm a dropdown!",
	Default = 1,
	List = {"A", "B", "C", "D"},
	Callback = print
})

ExampleSection:InputField({
	Text = "I'm a inputfield!",
	Default = "Text here!",
	Callback = print
})
```
# Welcome to the Dhruvass wiki!

## Loading up!

```lua
local Dhruvass = loadstring(game:HttpGet("https://raw.githubusercontent.com/piosterk/Dhruvass/main/obfuscated.lua"))()
local Loaded = Dhruvass:Load()
```

## Adding Key System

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
```

## Windows!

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
		Username = game.Players.LocalPlayer,
		Membership = "Tester"
	}
})
```

## Tabs & Sections!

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
		Username = game.Players.LocalPlayer,
		Membership = "Tester"
	}
})

local ExampleTab = ExampleWindow:Tab({
	Title = "Tab",
	Description = "Example",
        Image = "rbxassetid://0" -- Image Id
})
```
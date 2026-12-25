-- Generic item-icon renderer for inventory data supplied by your experience.
-- Install as a ModuleScript and pass a ScreenGui to IconInfoBox.new().

local ReplicatedStorage = game:GetService("ReplicatedStorage")

local IconInfoBox = {}
IconInfoBox.__index = IconInfoBox

local COLOR = {
	Panel = Color3.fromRGB(18, 22, 29),
	Card = Color3.fromRGB(35, 42, 53),
	Border = Color3.fromRGB(72, 83, 100),
	Accent = Color3.fromRGB(117, 215, 194),
	Text = Color3.fromRGB(239, 242, 247),
	Muted = Color3.fromRGB(158, 170, 187),
}
local COLUMNS, CELL_HEIGHT, GAP = 4, 76, 6

local function create(class, properties, parent)
	local object = Instance.new(class)
	for key, value in pairs(properties) do
		object[key] = value
	end
	object.Parent = parent
	return object
end

local function corner(parent, radius)
	create("UICorner", {CornerRadius = UDim.new(0, radius)}, parent)
end

local function outline(parent)
	create("UIStroke", {Color = COLOR.Border, Thickness = 1}, parent)
end

local function text(parent, value, position, size, textSize, color)
	return create("TextLabel", {
		BackgroundTransparency = 1,
		Position = position,
		Size = size,
		Text = value,
		TextColor3 = color or COLOR.Text,
		TextSize = textSize,
		Font = Enum.Font.GothamMedium,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
	}, parent)
end

local function normalizeAsset(value)
	if type(value) == "number" and value > 0 then
		return "rbxassetid://" .. tostring(math.floor(value))
	end
	if type(value) ~= "string" then return nil end
	value = value:match("^%s*(.-)%s*$")
	if value == "" then return nil end
	if value:match("^%d+$") then return "rbxassetid://" .. value end
	return value
end

local function getProperty(instance, property)
	local ok, value = pcall(function()
		return instance[property]
	end)
	return ok and normalizeAsset(value) or nil
end

function IconInfoBox.GetIcon(itemName)
	local items = ReplicatedStorage:FindFirstChild("ItemsList")
	local item = items and items:FindFirstChild(itemName)
	local properties = item and item:FindFirstChild("ItemProperties")
	local icon = properties and properties:FindFirstChild("ItemIcon")
	if not icon then return nil end
	return getProperty(icon, "Image")
		or getProperty(icon, "Texture")
		or getProperty(icon, "Value")
		or normalizeAsset(icon:GetAttribute("AssetId"))
		or normalizeAsset(icon:GetAttribute("Image"))
end

function IconInfoBox.new(parent, options)
	assert(typeof(parent) == "Instance" and (parent:IsA("ScreenGui") or parent:IsA("GuiObject")),
		"Expected a ScreenGui or a GuiObject")
	options = options or {}
	local self = setmetatable({ sections = {}, total = 0, order = 0 }, IconInfoBox)
	local pos = options.Position or Vector2.new(10, 50)
	self.frame = create("Frame", {
		Name = "IconInfoBox",
		Position = UDim2.fromOffset(pos.X, pos.Y),
		Size = UDim2.fromOffset(math.max(250, options.Width or 320), math.max(130, options.Height or 460)),
		BackgroundColor3 = COLOR.Panel,
		BorderSizePixel = 0,
		ClipsDescendants = true,
	}, parent)
	corner(self.frame, 7)
	outline(self.frame)
	local title = text(self.frame, options.Title or "Inventory", UDim2.fromOffset(10, 4), UDim2.new(1, -20, 0, 25), 17)
	title.Font = Enum.Font.GothamBold
	self.summary = text(self.frame, "0 items", UDim2.fromOffset(10, 29), UDim2.new(1, -20, 0, 18), 12, COLOR.Muted)
	create("Frame", {
		Position = UDim2.fromOffset(0, 52),
		Size = UDim2.new(1, 0, 0, 2),
		BackgroundColor3 = COLOR.Accent,
		BorderSizePixel = 0,
	}, self.frame)
	self.content = create("ScrollingFrame", {
		Name = "Content",
		Position = UDim2.fromOffset(8, 62),
		Size = UDim2.new(1, -16, 1, -70),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		CanvasSize = UDim2.fromOffset(0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		ScrollBarThickness = 4,
		ScrollBarImageColor3 = COLOR.Muted,
	}, self.frame)
	create("UIPadding", {PaddingRight = UDim.new(0, 6), PaddingBottom = UDim.new(0, 6)}, self.content)
	create("UIListLayout", {
		SortOrder = Enum.SortOrder.LayoutOrder,
		Padding = UDim.new(0, 9),
	}, self.content)
	return self
end

function IconInfoBox:_nextOrder()
	self.order += 1
	return self.order
end

function IconInfoBox:Clear()
	for _, child in ipairs(self.content:GetChildren()) do
		if child:IsA("GuiObject") then child:Destroy() end
	end
	self.sections = {}
	self.currentSection = nil
	self.total = 0
	self.order = 0
	self.summary.Text = "0 items"
	self.content.CanvasPosition = Vector2.zero
end

function IconInfoBox:AddSection(sectionName)
	local section = create("Frame", {
		Name = tostring(sectionName),
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 23),
		LayoutOrder = self:_nextOrder(),
	}, self.content)
	local heading = text(section, tostring(sectionName), UDim2.fromOffset(0, 0), UDim2.new(1, 0, 0, 21), 13, COLOR.Accent)
	heading.Font = Enum.Font.GothamBold
	local grid = create("Frame", {
		Name = "Grid",
		Position = UDim2.fromOffset(0, 23),
		Size = UDim2.new(1, 0, 0, 0),
		BackgroundTransparency = 1,
	}, section)
	create("UIGridLayout", {
		CellSize = UDim2.new(1 / COLUMNS, -math.ceil(((COLUMNS - 1) * GAP) / COLUMNS), 0, CELL_HEIGHT),
		CellPadding = UDim2.fromOffset(GAP, GAP),
		FillDirectionMaxCells = COLUMNS,
		SortOrder = Enum.SortOrder.LayoutOrder,
	}, grid)
	local data = {frame = section, grid = grid, slots = 0}
	table.insert(self.sections, data)
	self.currentSection = data
	return section
end

function IconInfoBox:AddItem(itemName, quantity)
	assert(type(itemName) == "string" and itemName ~= "", "Expected a nonempty item name")
	quantity = math.max(1, math.floor(tonumber(quantity) or 1))
	if not self.currentSection then self:AddSection("Items") end
	local section = self.currentSection
	section.slots += 1
	self.total += quantity
	self.summary.Text = tostring(self.total) .. (self.total == 1 and " item" or " items")
	local slot = create("Frame", {
		Name = itemName,
		BackgroundColor3 = COLOR.Card,
		BorderSizePixel = 0,
		LayoutOrder = section.slots,
		ClipsDescendants = true,
	}, section.grid)
	corner(slot, 5)
	outline(slot)
	local icon = IconInfoBox.GetIcon(itemName)
	if icon then
		create("ImageLabel", {
			Name = "ItemIcon",
			Position = UDim2.fromOffset(4, 4),
			Size = UDim2.new(1, -8, 1, -24),
			BackgroundTransparency = 1,
			Image = icon,
			ScaleType = Enum.ScaleType.Fit,
		}, slot)
	else
		local fallback = text(slot, "?", UDim2.fromOffset(0, 0), UDim2.new(1, 0, 1, -20), 24, COLOR.Muted)
		fallback.TextXAlignment = Enum.TextXAlignment.Center
	end
	local name = text(slot, itemName, UDim2.new(0, 3, 1, -18), UDim2.new(1, -6, 0, 16), 10)
	name.TextXAlignment = Enum.TextXAlignment.Center
	if quantity > 1 then
		local amount = text(slot, "x" .. tostring(quantity), UDim2.fromOffset(3, 2), UDim2.new(1, -7, 0, 15), 11, COLOR.Accent)
		amount.TextXAlignment = Enum.TextXAlignment.Right
		amount.TextStrokeTransparency = 0.3
		amount.ZIndex = 3
	end
	local rows = math.ceil(section.slots / COLUMNS)
	local height = rows * CELL_HEIGHT + math.max(0, rows - 1) * GAP
	section.grid.Size = UDim2.new(1, 0, 0, height)
	section.frame.Size = UDim2.new(1, 0, 0, height + 23)
	return slot
end

function IconInfoBox:SetVisible(visible)
	self.frame.Visible = visible == true
end

function IconInfoBox:Destroy()
	self.frame:Destroy()
end

return IconInfoBox

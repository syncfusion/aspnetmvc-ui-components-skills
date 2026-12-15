# Drag and Drop in ASP.NET MVC ListBox

## Table of Contents
- [Overview](#overview)
- [Enable Drag & Drop](#enable-drag--drop)
- [Single ListBox Drag](#single-listbox-drag)
- [Dual-ListBox Pattern](#dual-listbox-pattern)
- [Scope Configuration](#scope-configuration)
- [Drop Zones](#drop-zones)
- [Advanced Patterns](#advanced-patterns)

## Overview

The ListBox supports drag-and-drop operations for reordering items or transferring items between lists.

**Key Concepts:**
- **Drag:** User picks item(s) from list
- **Drop:** User places item(s) in destination
- **Scope:** Groups multiple ListBoxes for drag-drop interaction
- **AllowDragAndDrop:** Boolean to enable/disable drag-drop

**Use Cases:**
- Reorder list items (priority, sequence)
- Transfer items between lists (available → selected)
- Dual-list box interface (source → target)

## Enable Drag & Drop

### Single ListBox Reordering

Allow users to reorder items within a single ListBox.

**Controller:**
```csharp
public ActionResult Index()
{
    List<string> priorities = new List<string> 
    { 
        "High Priority", 
        "Medium Priority", 
        "Low Priority", 
        "Backlog"
    };
    ViewBag.Priorities = priorities;
    return View();
}
```

**View:**
```razor
<h3>Drag to Reorder Priorities</h3>

@Html.EJS()
    .ListBox("priorities")
    .DataSource((IEnumerable<string>)ViewBag.Priorities)
    .AllowDragAndDrop(true)  // Enable drag-drop
    .Render()
```

**Behavior:**
- User drags "High Priority" to bottom
- List reorders: Medium → Low → Backlog → High

**Visual Feedback:**
- Dragged item shows as semi-transparent
- Drop target shows insertion line
- Item snaps to new position on drop

### Disabled Items During Drag

Prevent certain items from being dragged.

**Controller:**
```csharp
public ActionResult Index()
{
    var items = new List<object>
    {
        new { id = 1, text = "Read-only Header", enabled = false },
        new { id = 2, text = "Task 1", enabled = true },
        new { id = 3, text = "Task 2", enabled = true },
        new { id = 4, text = "Task 3", enabled = true }
    };
    ViewBag.Items = items;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .Fields(f => f
        .Text("text")
        .Value("id")
        .Disabled("enabled")
    )
    .AllowDragAndDrop(true)
    .Render()
```

**Result:**
- "Read-only Header" cannot be dragged (grayed out)
- Tasks 1-3 can be dragged and reordered

## Dual-ListBox Pattern

Transfer items from source list to target list (left-to-right or vice versa).

### Basic Dual-ListBox Setup

**Controller:**
```csharp
public ActionResult Index()
{
    // Available skills
    List<object> available = new List<object>
    {
        new { id = 1, name = "C#" },
        new { id = 2, name = "JavaScript" },
        new { id = 3, name = "Python" },
        new { id = 4, name = "SQL" },
        new { id = 5, name = "HTML/CSS" }
    };
    
    // Selected skills (can be pre-populated)
    List<object> selected = new List<object>
    {
        new { id = 6, name = "React" }
    };
    
    ViewBag.AvailableSkills = available;
    ViewBag.SelectedSkills = selected;
    return View();
}
```

**View (Side-by-Side ListBoxes):**
```razor
<div style="display: flex; gap: 20px;">
    <!-- Source List -->
    <div>
        <h4>Available Skills</h4>
        @Html.EJS()
            .ListBox("available")
            .DataSource((IEnumerable<object>)ViewBag.AvailableSkills)
            .Fields(f => f
                .Text("name")
                .Value("id")
            )
            .AllowDragAndDrop(true)
            .Scope("skills")  // Connect to target
            .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
            .Render()
    </div>
    
    <!-- Target List -->
    <div>
        <h4>My Skills</h4>
        @Html.EJS()
            .ListBox("selected")
            .DataSource((IEnumerable<object>)ViewBag.SelectedSkills)
            .Fields(f => f
                .Text("name")
                .Value("id")
            )
            .AllowDragAndDrop(true)
            .Scope("skills")  // Connect to source
            .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
            .Render()
    </div>
</div>

<style>
    div[role="listbox"] {
        border: 1px solid #ccc;
        min-height: 300px;
        padding: 10px;
        border-radius: 4px;
    }
</style>
```

**User Workflow:**
1. User sees "Available Skills" list on left
2. User drags "C#" from left to right "My Skills"
3. "C#" moves to right list, removed from left
4. User can drag back to undo selection

### Dual-ListBox with Buttons

Add buttons for bulk operations.

```razor
<div style="display: flex; align-items: center; gap: 10px;">
    <!-- Available -->
    <div style="flex: 1;">
        <h4>Available</h4>
        @Html.EJS()
            .ListBox("available")
            .DataSource((IEnumerable<object>)ViewBag.Available)
            .Fields(f => f.Text("name").Value("id"))
            .AllowDragAndDrop(true)
            .Scope("transfer")
            .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
            .Height("250px")
            .Render()
    </div>
    
    <!-- Buttons -->
    <div>
        <button type="button" onclick="moveToSelected()" class="btn btn-sm">→</button>
        <br />
        <button type="button" onclick="moveToAvailable()" class="btn btn-sm">←</button>
        <br />
        <button type="button" onclick="moveAllToSelected()" class="btn btn-sm">⟹</button>
        <br />
        <button type="button" onclick="moveAllToAvailable()" class="btn btn-sm">⟸</button>
    </div>
    
    <!-- Selected -->
    <div style="flex: 1;">
        <h4>Selected</h4>
        @Html.EJS()
            .ListBox("selected")
            .DataSource((IEnumerable<object>)ViewBag.Selected)
            .Fields(f => f.Text("name").Value("id"))
            .AllowDragAndDrop(true)
            .Scope("transfer")
            .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
            .Height("250px")
            .Render()
    </div>
</div>

<script>
    function moveToSelected() {
        var available = document.getElementById('available').ej2_instances[0];
        var selected = document.getElementById('selected').ej2_instances[0];
        
        var selectedIndices = available.selectedItemsIndex;
        var selectedItems = available.getSelectedItems();
        
        // Add to target
        if (selectedItems.value) {
            selectedItems.value.forEach(function(val) {
                if (!selected.value.includes(val)) {
                    selected.value.push(val);
                }
            });
        }
        
        // Remove from source
        selectedIndices.sort((a, b) => b - a).forEach(function(idx) {
            available.value.splice(idx, 1);
        });
        
        available.clearSelection();
        available.refresh();
        selected.refresh();
    }
    
    function moveAllToSelected() {
        var available = document.getElementById('available').ej2_instances[0];
        var selected = document.getElementById('selected').ej2_instances[0];
        
        // Move all from available to selected
        if (available.value) {
            available.value.forEach(function(val) {
                if (!selected.value.includes(val)) {
                    selected.value.push(val);
                }
            });
            available.value = [];
            available.refresh();
            selected.refresh();
        }
    }
    
    function moveToAvailable() {
        var available = document.getElementById('available').ej2_instances[0];
        var selected = document.getElementById('selected').ej2_instances[0];
        
        var selectedIndices = selected.selectedItemsIndex;
        var selectedItems = selected.getSelectedItems();
        
        // Add to source
        if (selectedItems.value) {
            selectedItems.value.forEach(function(val) {
                if (!available.value.includes(val)) {
                    available.value.push(val);
                }
            });
        }
        
        // Remove from target
        selectedIndices.sort((a, b) => b - a).forEach(function(idx) {
            selected.value.splice(idx, 1);
        });
        
        selected.clearSelection();
        available.refresh();
        selected.refresh();
    }
    
    function moveAllToAvailable() {
        var available = document.getElementById('available').ej2_instances[0];
        var selected = document.getElementById('selected').ej2_instances[0];
        
        // Move all from selected to available
        if (selected.value) {
            selected.value.forEach(function(val) {
                if (!available.value.includes(val)) {
                    available.value.push(val);
                }
            });
            selected.value = [];
            available.refresh();
            selected.refresh();
        }
    }
</script>
```

## Scope Configuration

### Connecting Multiple ListBoxes

The `Scope` property groups multiple ListBoxes for drag-drop interaction.

**Without Scope (isolated):**
```razor
@Html.EJS()
    .ListBox("list1")
    .DataSource((IEnumerable<string>)ViewBag.Data)
    .AllowDragAndDrop(true)
    // No Scope - can only reorder within itself
    .Render()

@Html.EJS()
    .ListBox("list2")
    .DataSource((IEnumerable<string>)ViewBag.Data)
    .AllowDragAndDrop(true)
    // No connection to list1
    .Render()
```

**With Scope (connected):**
```razor
@Html.EJS()
    .ListBox("list1")
    .DataSource((IEnumerable<string>)ViewBag.Data)
    .AllowDragAndDrop(true)
    .Scope("shared")  // Same scope for all connected lists
    .Render()

@Html.EJS()
    .ListBox("list2")
    .DataSource((IEnumerable<string>)ViewBag.Data)
    .AllowDragAndDrop(true)
    .Scope("shared")  // Same scope = items can transfer
    .Render()
```

### Three-Way Transfer

Connect three ListBoxes with same scope.

```razor
<div style="display: flex; gap: 20px;">
    <!-- Unassigned -->
    <div>
        <h4>Unassigned</h4>
        @Html.EJS()
            .ListBox("unassigned")
            .DataSource((IEnumerable<object>)ViewBag.Unassigned)
            .AllowDragAndDrop(true)
            .Scope("team")
            .Render()
    </div>
    
    <!-- Team A -->
    <div>
        <h4>Team A</h4>
        @Html.EJS()
            .ListBox("teamA")
            .DataSource((IEnumerable<object>)ViewBag.TeamA)
            .AllowDragAndDrop(true)
            .Scope("team")
            .Render()
    </div>
    
    <!-- Team B -->
    <div>
        <h4>Team B</h4>
        @Html.EJS()
            .ListBox("teamB")
            .DataSource((IEnumerable<object>)ViewBag.TeamB)
            .AllowDragAndDrop(true)
            .Scope("team")
            .Render()
    </div>
</div>
```

Users can drag items between any three lists freely.

## Drop Zones

### Restricted Drop Areas

Allow dropping only in specific areas.

**Concept:** Use CSS and JavaScript to validate drop zones.

```razor
<!-- Source - can drag from here -->
<div id="source-zone" class="drag-source">
    @Html.EJS()
        .ListBox("source")
        .DataSource((IEnumerable<string>)ViewBag.Items)
        .AllowDragAndDrop(true)
        .Scope("restricted")
        .Render()
</div>

<!-- Target - can only drop here -->
<div id="target-zone" class="drag-target" style="min-height: 200px; border: 2px dashed #ccc; padding: 10px;">
    <p>Drop zone - items can only be dropped here</p>
    @Html.EJS()
        .ListBox("target")
        .AllowDragAndDrop(true)
        .Scope("restricted")
        .Render()
</div>

<style>
    .drag-source {
        background-color: #f0f0f0;
    }
    
    .drag-target {
        background-color: #e8f4f8;
        border-radius: 4px;
    }
    
    .drag-target.drag-over {
        background-color: #cce5ff;
        border-color: #0066cc;
    }
</style>
```

## Advanced Patterns

### Pattern 1: Drag & Drop with Persistence

Save reordered items to server.

```csharp
[HttpPost]
public ActionResult SaveOrder(List<int> itemIds)
{
    // itemIds are in new order
    for (int i = 0; i < itemIds.Count; i++)
    {
        var item = _db.Items.Find(itemIds[i]);
        item.SortOrder = i;
    }
    _db.SaveChanges();
    return Json(new { success = true });
}
```

**JavaScript:**
```javascript
// On drop complete, save to server
function saveOrder() {
    var listBox = document.getElementById('items').ej2_instances[0];
    var currentOrder = listBox.value;
    
    fetch('/Home/SaveOrder', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ itemIds: currentOrder })
    }).then(r => r.json())
     .then(data => console.log('Order saved'));
}
```

### Pattern 2: Undo/Redo Drag Operations

Track drag history.

```javascript
var dragHistory = [];

function onItemDragStart(args) {
    dragHistory.push({
        source: args.source,
        target: args.target,
        index: args.index
    });
}

function undoLastDrag() {
    if (dragHistory.length > 0) {
        var last = dragHistory.pop();
        // Restore previous state
    }
}
```

### Pattern 3: Conditional Drop (Only Accept Certain Items)

```javascript
function onItemDrop(args) {
    var sourceItem = args.source;
    var targetList = args.target;
    
    // Only allow dropping if item meets criteria
    if (sourceItem.status === 'approved') {
        args.cancel = false;  // Allow drop
    } else {
        args.cancel = true;   // Prevent drop
        alert('Only approved items can be moved');
    }
}
```

View:
```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .AllowDragAndDrop(true)
    .Drop("onItemDrop")
    .Render()
```

### Pattern 4: Visual Feedback During Drag

```csharp
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<string>)ViewBag.Items)
    .AllowDragAndDrop(true)
    .DragStart("onDragStart")
    .Drop("onDrop")
    .Render()
```

```javascript
function onDragStart(args) {
    console.log("Dragging: " + args.text);
    // Visual feedback: show count of selected items
}

function onDrop(args) {
    console.log("Dropped at index: " + args.index);
    // Show confirmation
}
```

## Common Drag-Drop Scenarios

| Scenario | Pattern |
|----------|---------|
| Reorder priority list | Single ListBox with AllowDragAndDrop |
| Transfer skills | Dual-ListBox with Scope |
| Assign to teams | Three-way ListBox transfer |
| Shopping cart | Available → Cart ListBoxes |
| Feature voting | Drag to reorder importance |
| Permission assignment | Available → Assigned permissions |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Can't drag between lists | Verify same Scope on both ListBoxes |
| Drop not working | Ensure AllowDragAndDrop(true) on both |
| Items duplicate on drag | Check if removing from source properly |
| Visual feedback missing | Add custom CSS for drag-over states |
| Performance slow on large lists | Use virtual scrolling or pagination |

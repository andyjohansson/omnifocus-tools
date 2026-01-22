# OmniFocus Plugins

Collection of Omni Automation plugins for OmniFocus.

## Add to Navigation

**File:** `AddToNavigation.omnijs`

### Purpose

Quickly add selected project(s) to a "Navigation" project as representative tasks. This supports the Cal Newport + Kourosh Dini productivity system where you track active projects in a meta-project.

### Features

- Creates a representative task in "Navigation" project with the same name as the selected project
- Automatically tags the task with @Backlog (Status → Backlog)
- Adds a link back to the original project in the task note (`omnifocus:///task/[id]`)
- Opens the Navigation perspective after adding
- Shows success alert with count of added projects
- Works with multiple selected projects

### Installation

1. Download `AddToNavigation.omnijs`
2. Double-click the file in Finder
3. OmniFocus will open and prompt to install
4. Click "Install"

### Usage

1. In OmniFocus, select one or more projects
2. Right-click on the selected project(s)
3. Click "Add to Navigation" (folder+plus icon)
4. The representative task(s) are created in your Navigation project

### Requirements

- OmniFocus Pro (Omni Automation requires Pro)
- A project named "Navigation" must exist
- Optionally: A tag named "Backlog" under a "Status" parent tag

### System Integration

This plugin is part of a larger Newport + Dini productivity system. See the main system documentation for:
- How Navigation project fits into weekly planning
- Tag structure (Status tags: Backlog, In Progress, Blocked, Waiting)
- Perspective setup
- Daily and weekly rituals

### Icon

Uses SF Symbol: `plus.rectangle.on.folder.fill`

### Version

1.0 - Initial release (2026-01-22)

### Author

Andy Johansson

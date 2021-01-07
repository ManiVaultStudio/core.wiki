## Introduction
two line intro

For successful builds, your plugin has a dependency on a specific HDPS/core version. See more info on the core API versioning here.

## Scenarios

### I want to develop a new plugin feature without altering the core:
HDPS/**<your_plugin_name>**:feature/**<new_feature_name>**

_Note: The latest version of the core is used as a dependency in CI_

### I want to develop a plugin feature for a specific core version (without altering the core):
HDPS/**<your_plugin_name>**:feature/core_**<core_version>**/**<new_feature_name>**

_Example: HDPS/ScatterPlotPlugin:feature/core_0.1/add_selection_tool_

### I want to release a specific version of the core:
HDPS/core:release/**<core_version>**

_Example: HDPS/core:release/0.1_

### I want to release a specific version of a plugin:
HDPS/**<your_plugin_name>**:release/core_**<core_version>**/**<plugin_version>**

_Example: HDPS/ScatterPlotPlugin:release/core_0.1/1.0_

## Reasons for streamlining branching
CI: synchronized branch names > automatic build dependency
Transparency: plugin is comp. with which core version?
Ease of develop for features (new features)
Core + plugin spanning feature dev
Core > 1.0 houden we aan SAM-ware
- min v add features
- maj breaking changes

## The importance of CI
Multiple platforms? (Windows/Linux/Mac), dev configurable?
CI-ing a plugin requires that test against the appropriate core version (which is a dependency)

## Development flows

### Master/main
Always be green
Example: HDPS/core:main + HDPS/ScatterPlotPlugin:main 


### Scenario 2: Plugin feature development
Suppose the scatterplot plugin requires a change of the core (request data set implementation change). Both core and ScatterPlotPlugin get a feature branch: 
feature/implement_new_feat. 

The CI system will create an artif with the name hdps-core/implement_new_feat and ScatterPlotPlugin/implement_new_feat and link the dependency correctly. 

## Branch naming for (core + plugin) releases







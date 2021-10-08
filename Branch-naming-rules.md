## Introduction
HDPS is a multi-platform application, and therefore the [CI](Continuous-integration-overview) builds on multiple platforms. For successful builds, your plugin has a dependency on a specific [HDPS/core](https://github.com/hdps/core) [version](HDPS-core-API-versioning). This dependency is made explicit in the various branch names.

## Rules for naming feature branches

### I want to develop a common feature that changes the core and one (or more) plugin(s) simultaneously
Example with **core**, **plugin_a** and **plugin_b** - use synchronized feature branchnames:
|Repository|Branch name|
--- | --- 
| HDPS/**core** | feature/**<new_feature_name>** |  
| HDPS/**<plugin_a>** | feature/**<new_feature_name>** |
| HDPS/**<plugin_b>** | feature/**<new_feature_name>** |

### I want to develop a new plugin feature without altering the core:

|Repository|Branch name|
--- | --- 
| HDPS/**<your_plugin_name>** | feature/**<new_feature_name>** |

_Note: In this case the latest version of the core on master/main will be used is used as the core dependency in CI_

### I want to develop a plugin feature for a specific core version (without altering the core):

|Repository|Branch name|
--- | --- 
| HDPS/**<your_plugin_name>** | feature/core_**<core_version>**/**<new_feature_name>** |

_Example: HDPS/ScatterPlotPlugin:feature/core_0.1/add_selection_tool_

## Rules for release branches

### I want to release a specific version of the core:


|Repository|Branch name|
--- | --- 
| HDPS/core | release/**<core_version>** |

_Example: HDPS/core:release/0.1_

### I want to release a specific version of a plugin:

|Repository|Branch name|
--- | --- 
| HDPS/**<your_plugin_name>** | release/core_**<core_version>**/**<plugin_version>** |

_Example: HDPS/ScatterPlotPlugin:release/core_0.1/1.0_







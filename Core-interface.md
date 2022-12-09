## Breakdown of the core API
The core interface class provides all functionality to manage:
* Data and data hierarchy
* Layout
* Plugins
## Obtaining a pointer to the core interface
There are two ways to obtain access to the core
* From within a plugin, each plugin has a `_core` member which points to the core
* Globally by calling `Application::core()` (requires include: `#include <Application.h>`)
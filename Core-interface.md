## Obtaining a pointer to the core interface
There are two ways to obtain access to the core
* From within a plugin, each plugin has a `_core` member which points to the core
* Globally by invoking: `Application::core()`, this requires the application include: `#include <Application.h>`
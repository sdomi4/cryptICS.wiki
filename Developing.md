# Developing for CryptICS

## Modularity
To enable easy expansion of CryptICS without needing to extensively understand the codebase, CryptICS is built with modularity in mind.

As long as some conventions are followed when creating a module, new modules are automatically loaded and integrated into the frontend without any changes to the existing code.
### Backend module discovery / loading
At startup, the backend discovers all modules located in the `/backend/plugins` directory and attempts to load each plugin and it's API endpoints by creating an instance of the `Plugin` class that should be part of the module.

The loading routine also saves lists of modules and API endpoints to later expose to the frontend.
Modules can be explicitly excluded from being loaded or can be placed in an internal directory to be reused in other modules.

Modules can also declare dependencies on other modules, so breakages or missing modules will not lead to other issues when modules without the requisite dependencies are loaded.

### Frontend modularity
The homepage dynamically loads any new modules found during backend module discovery, with the information supplied within the backend module itself. Each new page can then be created as an individual or multiple dedicated files without modifying any existing code.

To maintain a consistent look and feel, a Svelte layout is used to have a navbar header for all pages automatically. Beyond that, pages can be created without any further restrictions using the backend.

Ideally, pages should always use server-side rendering both for performance and to potentially allow hosting the backend locally without exposing it to the user.

## Conventions for a module
In short, a module:
- Must hold all primary logic and API endpoints within a `Plugin()` class
- Must contain the necessary metadata as class attributes
- Must instantiate a FastAPI router to expose endpoints
- Should use type checking with Pydantic

### Plugin Class
The main logic of each module is contained in the plugin class. This class hase some set attributes, and is instantiated when loaded as a module by the main program.
The class does not need any specific constructors, but must contain the following:
- Attribute `name`: The name prefixed with `plugins.`, so "`plugins.example`"
- Attribute `dependencies`: List of other modules this module might rely on, e.g. `[plugins.diff, plugins.data_conversion]` to use generic utility plugins
- Attribute `endpoints`: List of pages that are present in the frontend for this plugin. While this removes full independence of the backend and frontend, it is really useful to build dynamic headers / pages.

Endpoints Format:
```python
# Endpoint for the link to be placed on the homepage
{
  "uri": "/plugins/example",
  "tag": "homepage",
  "description": "Example"
},
# Endpoint for a link in the navbar
{
  "uri": "/plugins/example/test",
  "tag": "navbar",
  "description": "Test"
}
```
Only the tags `homepage` and `navbar` are defined, but additional tags can be added for any wanted functionality. This info is exposed to the frontend through the backend API at `/plugins/homepage` and `/plugins/navbar/{plugin}` respectively.
The `description` field contains the text that is displayed on the frontend page.

### Metadata

### FastAPI Endpoints

### Type Checking


# Creating a new (example) module
## Backend


## Frontend
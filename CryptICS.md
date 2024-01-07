# CryptICS

## Requirements and Concepts
CryptICS was build with two primary Requirements in mind:
* it should be modular and extensible
* it should be usable and compatible across different systems

With this in mind the decision to build a frontend and backend with different technologies was made to best fulfill these requirements – a Web UI would be usable across almost all devices without the need for an installation, and the backend could be built with modularity in mind.

For the backend, Python and FastAPI are used, as Python supports modularity easily using Importlib, while Svelte is used as a modern Frontend framework with server-side rendering.

## Backend plugin discovery
To support adding new plugins/modules without changes to existing code, a plugin discovery mechanism is implemented in `main.py`. All python files in the `/plugins` directory are checked for a `Plugin` class, which is then loaded. The exact conventions and required attributes are described in the "Developing" wiki page.

During plugin discovery, plugin dependencies are checked, and contained endpoints are added to central attributes used to present metadata through the API. Finally, the plugin is checked for a FastAPI router, and the plugin routes are added to the primary FastAPI instance.
```python
for plugin in _plugins:
    dependencies = True
    if plugin.dependencies:
        for dependency in plugin.dependencies:
            _plugin_info[plugin.name]["dependencies"].append(dependency)
            if dependency not in _plugin_info.keys():
                print("Dependency", dependency, "not found, not registering endpoints for", plugin.name)
                dependencies = False
    if plugin.endpoints:
        print(plugin.endpoints)
        for endpoint in plugin.endpoints:
            if endpoint["tag"] not in _plugin_info[plugin.name]["endpoints"]:
                _plugin_info[plugin.name]["endpoints"][endpoint["tag"]] = []
            _plugin_info[plugin.name]["endpoints"][endpoint["tag"]].append(endpoint["uri"])
            if endpoint["tag"] == "homepage":
                _homepage.append(endpoint)
            elif endpoint["tag"] == "navbar":
                if plugin.name not in _navbar.keys():
                    _navbar[plugin.name] = []
                _navbar[plugin.name].append(endpoint)


    plugin_register = plugin.register()
    if plugin_register and dependencies:
        app.include_router(plugin_register)
```

## Frontend structure and Layout
The frontend homepage loads all present plugins using the `/plugins/homepage` endpoint, which presents some of the plugin metadata gathered during plugin discovery. Based on this, links to all present plugins are displayed on the homepage.

The frontend was build with multilanguage support in mind, and the navbar implements a language toggle by default. Some of the text loaded from the backend is not yet translatable, which is something that might be updated in the future.

The frontend is split into routes, with the plugin subpages being located in the `/src/routes/plugins/` directory. A Svelte Layout is available which is inherited to all plugin routes, adding a navbar and footer element to all nested pages.

Currently, no central stylesheet is ready, so some CSS might need to be rewritten a few times. A central stylesheet will be created in the future.

## Future changes
In the future, the primary structure of CryptICS should remain mostly unchanged, with new modules being added for new functionality. Some minor changes might be introduced for plugin metadata, especially how the `endpoints` attribute is handled and used in the frontend portion.
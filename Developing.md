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
The class does not need any specific constructors, but should contain the following:
- Attribute `name`: The name prefixed with `plugins.`, so "`plugins.example`"
- Attribute `dependencies`: List of other modules this module might rely on, e.g. `[plugins.diff, plugins.data_conversion]` to use generic utility plugins
- Attribute `endpoints`: List of pages that are present in the frontend for this plugin. While this removes full independence of the backend and frontend, it is really useful to build dynamic headers / pages.
- Attribute `router`: instance of a FastAPI router, can be used to apply settings to all routes of this module
- Method `register`: used to register API endpoints during module loading. Must either return the fastAPI router or `None` if no API endpoints are used for some reason
- API Endpoint methods: Any number of FastAPI endpoint methods

### Metadata
**Endpoints**:
This is used to pull information directly into the frontend. While this removes the strong separation of front- and backend, it allows adding new modules and subpages without the need to modify the homepage or the navbar individually.

Format:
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

### FastAPI
The FastAPI router should be defined for each module seperately, and is then included in `main.py`. This means that individual settings can be applied per router, like a prefix for a module and its pages:
```python
    router = APIRouter(
        prefix="/plugins/example"
    )
```

Then, any number of FastAPI endpoints can be defined to be used as the modules functionality facing the frontend. Ideally, endpoints implement type checking to validate inputs made on the frontend and proper functionality of the backend responses.

The FastAPI setup should follow standard RESTful practices. Data should always be supplied as body parameters, not request parameters.

### Type Checking
When creating the FastAPI endpoints, type checking should be used to validate inputs and functionality. To do this, Pydantic can be directly integrated with FastAPI. First, create classes extending Pydantics `BaseModel` and define the parameter types that should be present:

```python
from pydantic import BaseModel

class ExampleRequest(BaseModel):
    one: list[int]
    two: str
    three: bool

# Pydantic doesn't allow all data types, e.g. a list of dicts is not supported. If needed, import ConfigDict from pydantic and add model_config
class ExampleResponse(BaseModel):
    model_config = ConfigDict(arbitrary_types_allowed=True)
    one: bool
    two: list
    three: list[dict]
```

Then, you can add these types to FastAPI endpoints:
```python
@router.post("/example", response_model=ExampleResponse)
    def example(group_request: ExampleRequest):
        return None
```
This way, the POST request sent to FastAPI is checked if it contains the fields defined in `ExampleRequest`, and the generated response is checked if it contains the fields defined in `ExampleResponse`. These types are also used to generate an automatic swaggerdoc of the API.

# Creating a new (example) module
Creating a new module is fairly simple – the main complexity is actually implementing the logic of whatever cryptographic principle to be demonstrated.

Example files are provided to serve as a framework to create a new module in the /example folder.

A new module needs at least the following files:
- a python file in `/backend/plugins`
- a new folder in `/frontend/src/routes/plugins/` with:
1. a `locales` folder containing a json file with text in all languages (for now, `de.json` and `en.json`)
2. a `+page.svelte` for the main module page
3. a `+page.server.js` if the page needs to pull any information from the backend

## Backend
To create a new backend module, copy `empty_plugin_example.py` to `/backend/plugins/` or create a new file, for example `new_module.py` (if an extra internal Python file is needed/wanted, place it in `/backend/util_internal/`):
```
| backend
| `- plugins
| | `- new_module.py
| | `- subgroups.py
| `- util_internal
| | `- new_util.py
| `- __init__.py
| `- main.py
```
### Required contents of a module
When creating a module, start out with imports and creating the plugin class with some required attributes:
```python
from fastapi import APIRouter
from pydantic import BaseModel

class Plugin():
    name = plugins.new_module
    dependencies = None
    endpoints = [
        {
            "uri": "/new_module",
            "tag": "homepage",
            "description": "New Module"
        },
        {
            "uri": "/new_module/one",
            "tag": "navbar"
        },
        {
            "uri": "/example/two",
            "tag": "navbar"
        }
    ]
``` 
With this, the new module already has:
- a name
- dependencies (none in our case)
- The URL /new_module that will be added to the homepage with the text "New Module"
- The URLs /new_module/one and /new_module/two that will be added to the navbar of /new_module

### Adding API logic
Next, add an API router, register method, and some endpoints:
```python
    router = APIRouter(
        prefix="/plugins"
    )

    def register(self):
        return self.router

    @router.get("/new_module", response_model=[])
    def one():
        # do things
        return {"message": "example"}
```

That's already it – the API endpoint `/new_module` will be loaded on the next restart of the fastapi webserver together with the plugin metadata.
## Frontend
Creating the frontend page is a bit more involved as the actual logic needed heavily depends on the way the corresponding backend is set up. Nevertheless, an empty barebone example is available in `/examples/frontend/`

### Setting up the folder structure for the Frontend
First, set up a new folder for your module in the `/frontend/src/routes/plugins/` directory, and the requisite subfolders for any subpages. Svelte expects a folder per route, where you can place both your `.svelte` files (basically the HTML for this route), any static files (images, translations, etc.), and `.js` files.

Inside the new folder for your module, create:
- a nested folder for any subpages you might need, `one` in the example below
Inside the new folder and each nested subpage folder, create:
- a locales folder with a JSON file per language, `de.json` and `en.json` for now
- a `+page.svelte` file for the page
- a `+page.server.js` file for any Serverside JS needed

The folder structure and the files is a bit overwhelming, but should look something like this:
```
| frontend
| `- src
| | `- images
| | `- lib
| | `- routes
| | | `- plugins
| | | | `- subgroups
| | | | `- new_module
| | | | | `- one
| | | | | | `- locales
| | | | | | | `- de.json
| | | | | | | `- en.json
| | | | | | `- +page.svelte
| | | | | | `- +page.server.js
| | | | | `- locales
| | | | | | `- de.json
| | | | | | `- en.json
| | | | | `- +page.svelte
| | | | | `- +page.server.js
```

### Creating the webpage

### Loading data from the backend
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
- 

# Creating a new (example) module
## Backend


## Frontend
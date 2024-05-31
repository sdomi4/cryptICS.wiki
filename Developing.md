# Developing for CryptICS

## Contents
* **[Getting started](https://github.com/sdomi4/cryptICS/wiki/Developing#getting-started)**: Step by step setup of a new, empty module
* **[Modularity](https://github.com/sdomi4/cryptICS/wiki/Developing#modularity)**: In-depth explanation on the modular architecture and the conventions for modules
* **[Reusable Components](https://github.com/sdomi4/cryptICS/wiki/Developing#reusable-components)**: Shared components that can be reused in modules
* **[Common Patterns](https://github.com/sdomi4/cryptICS/wiki/Developing#common-patterns)**: Code snippets for use cases and scenarios that multiple modules can use

# Getting Started

## Installation
If you haven't set up CryptICS for developing yet, check out the [Installation guide](https://github.com/sdomi4/cryptICS/wiki/Installation).

## Creating a new backend module
Creating a new module is fairly simple – the main complexity is actually implementing the logic of whatever cryptographic principle to be demonstrated.
If you just want to get going, you can find an empty example module to use as a starting point under [/example/backend/empty_plugin_example.py](https://github.com/sdomi4/cryptICS/blob/main/example/backend/empty_plugin_example.py).

### Creating the plugin file
To create a new backend module, copy the empty example module linked above to `/backend/plugins/` or create a new file in the same folder. This file will hold the API endpoints to be used.

If you want to add some extra logic to be reused in multiple endpoints or even modules, create a new file in `/backend/util_internal`. You can then import the logic created there in your plugin file (where example is your filename):
```python
from backend.util_internal.example import Class, method
```

### Setting up plugin metadata and required structure
When creating a module, start out with imports and creating the plugin class with some required attributes. For more details on the structure and conventions, see [the module conventions](https://github.com/sdomi4/cryptICS/wiki/Developing#conventions-for-a-module).
```python
# needed to set up API routes
from fastapi import APIRouter
# needed for type checking
from pydantic import BaseModel

# All logic/endpoints are contained in the Plugin class
class Plugin():
    # the new module name, needed as an identifier
    name = plugins.new_module
    # a list of names of modules needed for this to work
    dependencies = None
    # defining the main page for this module in the frontend with translations for the title
    endpoints = [
        {
            "uri": "/plugins/new_module",
            "tag": "homepage",
            "description": {
                "de": "Beispiel",
                "en": "Example"
            }
        }
    ]
``` 
With this, the new module already has:
- a name
- dependencies (none in our case), don't worry about these unless it's expected to run this module seperately somehow
- The URL /plugins/new_module that will be added to the homepage with the text "Beispiel"/"Example" depending on the selected language in the frontend

This means no edits to the homepage are necessary to have the new module appear on the homepage. If you want to test something out without adding it to the front page, you can just set `endpoints = []` and nothing is added to the homepage.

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

That's already it – the API endpoint `/plugins/new_module` will be loaded on the next restart of the fastapi webserver together with the plugin metadata. With this, you can also see and test the created API endpoints in FastAPIs automatically created [docs page](https://localhost:8000/docs).

## Creating a new frontend module
Creating the frontend page is a bit more involved as the actual logic needed heavily depends on the way the corresponding backend is set up. Nevertheless, an empty barebone example is available in under [/example/frontend/](https://github.com/sdomi4/cryptICS/tree/main/example/frontend).

### Setting up the folder structure for the Frontend
First, set up a new folder for your module in the `/frontend/src/routes/plugins/` directory, and the requisite subfolders for any subpages. Svelte expects a folder per route, where you can place both your `.svelte` files (basically the HTML for this route), any static files (images, translations, etc.), and `.js` files.

Inside the new folder for your module, create:
- a nested folder for any subpages you might need
Inside the new folder and each nested subpage folder, create:
- a locales folder with a JSON file per language, `de.json` and `en.json` for now
- a `+page.svelte` file for the page

### Setting up the page
The webpage is the `+page.svelte` file located in each folder for all routes. Subpages are represented by another `+page.svelte` file in a subfolder of a route. The Page automatically inherits a navbar and a footer from a Svelte Layout. 

In Svelte, you can use standard HTML syntax, with extra logic possible through Svelte. A few things are required by the standard navbar header included as a Svelte Layout.

First, add a `<script>` tag to add some default logic to interact with the language toggle and the navbar:
```svelte
<script>
    import '../../../style/globalStyle.css'
        
    import { title } from '$lib/title';
    import { backLink } from '$lib/title'
    import { pageTitle } from '$lib/stores.js';

    import de from './locales/de.json';
    import en from './locales/en.json';

    import { language } from '$lib/language';

    export let data;
    console.log(data);

    let translation;
    $: {
        translation = $language === 'en' ? en : de;
        title.set(translation.title);
        backLink.set('/plugins/example');
        pageTitle.set(translation.overviewtitle);
    }
</script>
```
The `title`, `backLink`, and `pageTitle`  imports are used to interact with the navbar and set these values dynamically. The language files are imported from the relative ./locales folder, containing the translated texts to be used in the body. The currently relevant translation can then be accessed using the translation variable referring to the field in the JSON file, for example {translation.infotext}. The currently active translation is switched by Sveltes reactivity functionality. Updating the titles and all `{translation}` variables.

Next, create your HTML <body> tag with whatever contents you want, and use a <style> tag to customize. To load and use data from the backend counterpart of your module, see the common patterns below.

There are some reusable components for common subjects (e.g. visualizing blocks of binary or hex data), to see how to use them on your page, check out the Components section.

### Translation files

To have multiple language variants available, JSON files with translated texts are used. Make sure to name each field the same in all translated variants so they can be accessed within the page body.

Example `de.json`:
```json
{
    "one": "Lorem ipsum in German",
    "two": "More Lorem ipsum in German"
}
```
Example counterpart `en.json`:
```json
{
    "one": "Lorem ipsum but in English",
    "two": "More Lorem ipsum but in English"
}
```

### Loading data

There are more or less three ways to load data from the backend API to be used on your page:
- Using a `load` function to load data on page load once (easiest, but can't use user input). If you want to load some static data (for example a random question to practice some calculations) once, without needing any further backend calls, this is the way to go.

- Using an `actions` function to load data after a form is submitted (easy, can use user input, but is a bit clunky). If you have one user input (for example submitting a string for encryption), not requiring any further backend calls, this is the way to go.

- Using a separate path in the frontend passing the data to the backend (trickier to handle, but can handle user data dynamically). If you need multiple dynamic user inputs (for example having the user introduce multiple faults in a ciphertext, one at a time), or can't have the page reload after the form submission, this is the way to go.

Depending on what you want to do with your page, you can get code snippets for setting up each variant below.

## Adding functionality to an existing module
If you want to add extra functionality (e.g. a new visualisation on it's own subpage) to an existing page/module, you will need to go through some of the code and make a few (small) modifications.

### Backend
In the backend, simply add routes to an existing module file, or simply create a new file and don't export any endpoints to be listed on the homepage. If you want to use existing logic, make sure to consult the [FastAPI swaggerdoc](http://localhost:8000/docs) for an easy overview of what's in place already.

### Frontend
Each module currently has an overview page, located at `/frontend/src/routes/plugins/{plugin}/+page.svelte`. This overview page provides a short intro and a link to individual visualisations or exercises relating to the module subject. Assuming you want to add a new one, you can just add an extra `div` with a new section in the page body:
```svelte
    <div class="sectioncontainer">
        {translation.introductiontext}
        <div class="sectionlink">
          <a href='/plugins/example/subpage'>{translation.title}</a>  
        </div>
    </div>
```
Make sure to add your introductory text and the title of the subpage to the translation files as well, and you're all set.
Other than that, no extra modifications should be necessary when adding a new visualisation, and you can work entirely within your subdirectory.
# Modularity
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

# Reusable Components
All reusable components can be found in `/frontend/src/lib/`. Below are the ones most suited for reuse. If you create any components, the `lib` directory is a good place to put them.

## Tab viewer
Creates multiple interactive tabs on the same page. Useful if you want to show the same concept multiple ways (e.g., one tab per block cipher mode).
There is a component handling the tab logic, which in turn expects a component for the content of each tab (you can reuse the same component with different props).

### Importing
```svelte
import Tabs from '$lib/Tabs.svelte';
// The component containing the tab contents:
import TabContentExample from '$lib/ecctabs/TabContentExample.svelte';
```

To set up the tabs, create an array called `tabs`, containing the necessary info. Each tab object shoud have a label (note how it can use the translations), the component being passed as the tab contents, and optionally props passed to that component (note how you can also pass the translation to the component):
```svelte
  $: tabs = [
    { label: translation.firstTab,
		 value: 1,
		 component: TabContentExample,
         props: {prop1: exampleVar, translation: translation}
		},
    { label: translation.secondTab,
		 value: 2,
		 component: TabContentExample,
         props: {prop1: exampleVar2, translation: translation}
		},
    { label: translation.thirdTab,
		 value: 3,
		 component: TabContentExample,
         props: {prop1: exampleVar3, translation: translation}
		}
  ];
```

Then, in the body, simply add the Tabs component:
```svelte
  <div class="tabs">
    <Tabs {tabs} />
  </div>
```
You can also add an `on:click` handler to react to the selected tab outside of the `Tabs` component.

## Data visualisations
These components are useful to display raw data in readable blocks. All of the components accept an array, and create a block of data per item in the array. The length of the data in each item can vary, the blocks are set up to linebreak after 16 characters (creating a neat square for a block of 128 characters, with 8 lines of 16).

Example blocks with binary data:

![image](https://github.com/sdomi4/cryptICS/assets/84572334/435ba121-a83e-4649-96a7-6c000f0e9df1)

### Static data blocks
If you just need a static, non-interactive visualisation of raw data. Accepts an array of strings, pass an array with 1 item for a single block.

```svelte
<script>
  import BlockViewer from '$lib/BlockViewer.svelte';
</script>

<body>
  <BlockViewer binaryblocks={arrayOfData} />
</body>
```
Despite the name `binaryblocks`, the BlockViewer accepts any array of strings as a prop, and can handle hex or any other data as well.

### Data blocks highlighting differences
If you want to highlight changes happening to data in real time (e.g. when introducing faults to the ciphertext transmission). Accepts two arrays of strings **of the same length**.

```svelte
<script>
  import ComparisonBlockViewer from '$lib/ComparisonBlockViewer.svelte';
</script>

<body>
  <ComparisonBlockViewer original={[originalString]} modified={[modifiedString]}/>
</body>
```
Note how a string is passed as a single item within an array to create a single block. The component shows the `modified` prop, highlighting all characters that have changed when compared to the `original` prop:

![image](https://github.com/sdomi4/cryptICS/assets/84572334/3e2b72e2-8cf7-4c25-9f69-56306ea248cb)

### Clickable data blocks
If you want the user to be able to interact with the data displayed in a block, useful to let the user modify data dynamically. Accepts an array of strings and a click handler function.

```svelte
<script>
  import ClickableBlockViewer from '$lib/ClickableBlockViewer.svelte';

  function handleBlockClick(letter, block, index) {
    // letter: the clicked character
    // block: the index of the block containing the letter
    // index: the index of the clicked letter within the block

    // do something with the modified data
    doStuff(block, index);
  }
</script>

<body>
  <ClickableBlockViewer binaryblocks={arrayOfData} onLetterClick={handleBlockClick}/>
</body>
```
Note the click handler function and what information it receives from the ClickableBlockViewer. The clicked character is highlighted, and the highlight is removed if clicked again. The ClickableBlockViewer does not update any data, you will need to update the `arrayOfData` prop yourself if you want it to reflect the intended change (e.g. flipping a bit).

## Data Blocks with input
If you want the user to be able to input a value into one of the data blocks. Accepts a handler function and the initial value the block should have.
```svelte
<script>
  function handleModifierChange(event) {
        if (event.detail === "") {
            return;
        }
        inputValue = event.detail;
        
        // do things with the user input
  }

  let initialValue = 42;
</script>

<body>
  <BlockInput on:inputChange={handleInputChange} inputValue={initialValue}/>
</body>
```

# Common Patterns

## Loading data from the backend
These loading patterns also can be combined, a common use case is initially loading some default or random data using a `load` function, and then updating that data dynamically through a seperate frontend route.
### Page load data
To load data from the backend, first create a `+page.server.js` next to your `+page.svelte`. This will run server-side only, so the backend API can be connected to locally, and secrets may be stored there.

To load static data from the backend, use a `load()` function in `+page.server.js`. This is run once on page load, and can be both a GET or POST request:
```js
import { API_BASE_URL } from '$lib/config';
export async function load({ }) {
    const apiResponse = await fetch(`${API_BASE_URL}/plugins/example/endpoint`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'accept': 'application/json'
        },
        body: JSON.stringify({
            initial_data: 42,
            modifier: 2
        })
    });
    const response = await apiResponse.json();
    console.log(response)
    return {
        status: 200,
        body: response
    };
}
```
The contents of the response can then be accessed in `+page.svelte` with a simple `let data;` directive; for example rendering the API response in list format using a for-each loop in `+page.svelte`:
```svelte
<script>
    export let data;
</script>

<body>
    {#each data.body as element}
        <div class = "container">
            <p class="data">{data.body.description}</p>
        </div>
    {/each}
</body>
```

### Loading data from a form input
To use a form in order to have to user supply data to the backend API, use `actions` instead. In the same file`+page.server.js`, instead have:
```js
import { API_BASE_URL } from '$lib/config';
export const actions = {
  default: async ({ request }) => {
    console.log(request);
    const data = await request.formData()
    console.log("===================")
    console.log(data);
    const apiResponse = await fetch(`${API_BASE_URL}/plugins/groups/subgroups`, {
      method: 'post',
      headers: {
        'Content-Type': 'application/json',
        'accept': 'application/json'
      },
      body: JSON.stringify({
        "things": data.get("an array").split(','),
        "thing": data.get("a string"),
        "int": parseInt(data.get("a number"))
      })
    });
  
    const result = await apiResponse.json();
    console.log(result);
    return {
      status: 200,
      body: result
    };
  }
};
```
`request.formData()` contains the form contents, which can be accessed using `data.get()`.
If you want to handle some form inputs differently from the same page (e.g. conditionally showing different forms), you can define seperate actions for each form instead of the `default` action.

In `+page.svelte`, you can then access the response with `let form;`. Make sure to default to empty data to avoid errors before form data is supplied:
```svelte
<script>
    export let form;
    let data = form?.body.data || []
</script>

<body>
    {#each data.body as element}
        <div class = "container">
            <p class="data">{data.description}</p>
        </div>
    {/each}
</body>
```
Note that even though Svelte handles the form submission on the same page, it causes a page reload and you will lose any other data / modifications made.
This means that handling multiple sequential user inputs or updating data live while maintaining state is hard.

### Dynamically loading data from the frontend
As an alternative to using a +page.server.js file to load data once (more or less), we can use a seperate route in the frontend, which then runs server side.

First, create a new frontend route for your call. Existing routes of this type are located in `/frontend/src/routes/backend`, although they can be placed anywhere really. Create a new subfolder / route for your backend call, and create a `+server.js` file inside:
```js
import { API_BASE_URL } from '$lib/config';

export async function POST({ request }) {
    const requestBody = await request.json();
    const response = await fetch(`${API_BASE_URL}/plugins/blockciphers/faults`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'accept': 'application/json'
        },
        body: JSON.stringify(requestBody)
    });
    const data = await response.json();
    return new Response(JSON.stringify(data), {
      headers: { 'Content-Type': 'application/json' }
    });
}
```
In this route, ideally just pass on a readymade payload to avoid spreading out the logic across multiple files. Logic should best be handled directly within the page.

In the `+page.svelte` script tag, add a function which calls this frontend route:
```svelte
    async function updateThings() {
        const payload = JSON.stringify({
            initial_data: initialData,
            modifier: modifier
        });
        const response = await fetch('/backend/homomorphic', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json'
            },
            body: payload
        })

        const updated_data = await response.json();
    }
```
Then, just bind this function to user action, and remember to do something with the response data, using Sveltes reactivity.
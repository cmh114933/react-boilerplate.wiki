## Folder Structure
```
src
|_ components
|_ constants
|_ containers
|_ ducks
|_ init
|_ pages
|_ services
App.js
```
## Folder function
```
components - Shared Dumb Components
constants - Styles (Font size, etc ...), API links
containers - Shared Smart Containers
ducks - Redux actions and reducers
init - Setup Wrappers (Redux Store, Persist, Apollo Setup, Router)
pages - website pages 
services - api wrapeprs, additional logic
```

## Folder Nesting
Nested folders only used in 2 scenarios
  1. Categorization of components by type
  2. Organization of compoennts by relation ()

```
components
  |_ templates
      |_ Template1.js
      |_ Template2.js
      |_ Template3.js
      |_ index.js
  |_ header
      |_ HeaderLeft.js
      |_ HeaderTitle.js
      |_ HeaderRight.js
      |_ index.js
```
Scenario 1. templates stores all different templates.  
Scenario 2. Header is a shared component, of which HeaderLeft, HeaderTitle and HeaderRight are only referenced by Header.
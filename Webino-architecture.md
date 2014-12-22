#### [[HOME]] / Webino in theory / Webino architecture

Webino architecture is highly focused on modularity.

### Packages levels

- **Framework level**
  - Core, framework-like packages, libraries
  - WebinoDev, WebinoDebug, WebinoDbDump, WebinoCanonicalRedirect, WebinoImageThumb, ...
- **Base level**
  - Packages based on top of a framework adapter package WebinoBase
  - WebinoDraw, WebinoData, WebinoNavigation, ...
- **Platform level**
  - Packages based on top of a platform package Webino
  - WebinoLang, WebinoImage, WebinoPage, ...
- **Application level**
  - Application specific packages, modules
  - WebinoPageWeb, WebinoPageAdmin, WebinoExampleTheme, ...

### Interactions & Data flow

Following diagram visualizes interactions and data flow from a database to view.

[![Webino Platform Data Flow](http://media.webino.sk/docs/webino/architecture/Data_flow_w640.jpg)](http://media.webino.sk/docs/webino/architecture/Data_flow.jpg)

1. User interacts with an application which sends a request.
2. Request is handled by router and dispatches an action handled by listeners, controllers.
3. Listeners, controllers fetches data from data services, data services fetches data from a database.
4. Listeners, controllers pushes data to the view model.
5. Renderer fetches data from view model and triggers events, generating view response to web application.

### Templating

- Object-Oriented templates

TODO

### Navigation

- Contextual navigation

TODO

### Data services

- Modular data services

## Continue on

Are you still interested?

[[Information for novices]]
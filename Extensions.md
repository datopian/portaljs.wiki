Extensions are Views, Backends or other pieces of code that build on Recline but which do not ship as part of the core distribution.

We suggest you structure extensions by:

* Putting them in their own repo named e.g. recline-view-{viewname} or recline-backend-{backendname}
* Including (essential):
  * README.md
  * the extension code itself name recline.view.{name}.js or recline.backend.{name}.js etc
  * [optional but recommended] a test for the extension
  * [optional] one or more demo html files showing your extension in action
* [Optional] You may want to include recline as a submodule for testing purposes if you need some of its code
        
        git submodule add git://github.com/okfn/recline.git

## List of Extensions

Please dive in and add your extension below. Suggest you include:

* Name / Title
* Link
* Description

### Views

#### OS Map View

Ordnance Survey Map View 

[http://oslabs.github.com/recline-view-osmap/](http://oslabs.github.com/recline-view-osmap/)

A new map view using the Ordnance Survey OpenSpaces tile service. It supports both the free and paid for (pro) stacks. More info and docs are found on the github project page.


### Backends
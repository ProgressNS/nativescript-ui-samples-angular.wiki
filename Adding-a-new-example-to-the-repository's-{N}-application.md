This page describes how the [NativeScript + Angular application](https://github.com/telerik/nativescript-ui-samples-angular/tree/release/sdkAngular) of this repository is designed to support new examples.

# Structure

In the sdkAngular folder of this repository you will find the runnable NativeScript + Angular application. This application is being updates constantly with the latest versions of all of its dependencies (Angular 2, nativescript-angular and nativescript-pro-ui). 

## Repository branches

There are two branches of the repository:

* **release** - the recommended and default branch which includes tested examples supported by the latest official releases of Angular 2, nativescript-angular and nativescript-telerik-ui-pro
* **master** - this is the branch where you can find all of the daily commits from the community and the nativescript-telerik-ui team. This is an unstable branch which is being use while the development of the next official release is being developed. Use with caution.

## Application navigation and loading of examples pattern

The sdkAngular application is designed to support infinite examples showing with a simple "list to list" navigation. The application presents a list of all of the components followed by a list of the available components examples/folder of examples and finally shows actual example (angular 2 @Component).

# Adding new example

In order to add an new example in a specific component (SideDrawer, ListView etc.) you have to do the following:

* Think of a name for the example, make sure its not too long but also that it makes it clear what that example is for, for example the [pull-to-refresh](https://github.com/telerik/nativescript-ui-samples-angular/tree/master/sdkAngular/app/listview/pull-to-refresh) shows how to enable the "pull to refresh" functionality of the RadListView component.
* Create a folder in the correct components folder with the name you picked for your "new example" ([example](https://github.com/telerik/nativescript-ui-samples-angular/tree/master/sdkAngular/app/sidedrawer/getting-started))
* In that folder create the required files for an new Angular 2 @Component, the [exmple-name.component.ts](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/sidedrawer/getting-started/getting-started.component.ts), [exmple-name.component.html](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/sidedrawer/getting-started/getting-started.component.html) and [example-name.component.css](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/sidedrawer/getting-started/getting-started.component.css) (if needed)
* Make sure you follow [Angular 2 style guide](https://angular.io/styleguide) when implementing new examples, for easier development you can turn on the [codelyzer](https://github.com/telerik/nativescript-ui-samples-angular/tree/release#enable-codelyzer) extension of Visual Studio Code editor.
* The sdkAngular application is using lazy loading which means that next you need to add the route for your new example to that UI component's `ngModule` `declarations` to which you are adding the example ([like this](https://github.com/telerik/nativescript-ui-samples-angular/blob/release/sdkAngular/app/sidedrawer/sidedrawer-examples.module.ts)).
* Next add a new [Route](https://angular.io/api/router/Route) to the Routes of that ngModule (## [like this](https://github.com/telerik/nativescript-ui-samples-angular/blob/release/sdkAngular/app/sidedrawer/sidedrawer-examples.routing.ts)).
* Add a new "root" Route to the _app.routes.ts_ and make sure to set the correct `loadChildren` for that UI components lazy routes ([like this](https://github.com/telerik/nativescript-ui-samples-angular/blob/release/sdkAngular/app/app.routing.ts)).
* Finally update the _mock-exampleItems.ts_ with your example. This is where the navigation of the app reads which example to show and where. Note that for simplicity the lazy loading is done by placing the component's class name as route and repeating it twice (example: `"path": "ListViewGettingStartedComponent/ListViewGettingStartedComponent"`) (in real app those routes should be something that has more meaning when reading) ([like this](https://github.com/telerik/nativescript-ui-samples-angular/blob/release/sdkAngular/app/navigation/mock-exampleItems.ts)).

When adding a folder to the structure of the application you need to set the `subItems` of the json ([example](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/navigation/mock-exampleItems.ts#L213-L233))
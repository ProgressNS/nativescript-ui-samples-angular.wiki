This page describes how the [NativeScript + Angular application](https://github.com/telerik/nativescript-ui-samples-angular/tree/release/sdkAngular) of this repository is designed to support new examples.

# Structure

In the sdkAngular folder of this repository you will find the runnable NativeScript + Angular application. This application is being updates constantly with the latest versions of all of its dependencies (Angular 2, nativescript-angular and nativescript-telerik-ui-pro). 

## Repository branches

There are two branches of the repository:

* **release** - the recommended and default branch which includes tested examples supported by the latest official releases of Angular 2, nativescript-angular and nativescript-telerik-ui-pro
* **master** - this is the branch where you can find all of the daily commits from the community and the nativescript-telerik-ui team. This is an unstable branch which is being use while the development of the next official release is being developed. Use with caution.

## Application navigation and loading of examples pattern

The sdkAngular application is designed to support infinite examples showing with a simple "list to list" navigation. The application presents a list of all of the components followed by a list of the available components examples/folder of examples and finally shows actual example (angular 2 @Component).

# Adding new example

In order to add an new example in a specific component (SideDrawer, ListView etc.) you have to do the following:

* Think of a name for the example, make sure its not too long but also that it makes it clear what that example is for, for example the [pull-to-refresh](https://github.com/telerik/nativescript-ui-samples-angular/tree/master/sdkAngular/app/listview/pull-to-refresh) shows how to enable the "pull to refresh" functionality of the RadListView component. It is not required to include the full name of the component (RadListView) in the name of your example but you can if you want to. Simply make sure to not be too long for no reason.
* Create a folder in the correct components folder with the name you picked for your "new example" ([example](https://github.com/telerik/nativescript-ui-samples-angular/tree/master/sdkAngular/app/sidedrawer/getting-started))
* In that folder create the required files for an new Angular 2 @Component, the [exmple-name.component.ts](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/sidedrawer/getting-started/getting-started.component.ts), [exmple-name.component.html](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/sidedrawer/getting-started/getting-started.component.html) and [example-name.component.css](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/sidedrawer/getting-started/getting-started.component.css) (if needed)
* Make sure you follow[Angular 2 style guide](https://angular.io/styleguide) when implementing new examples, for easier development you can turn on the [codelyzer](https://github.com/telerik/nativescript-ui-samples-angular/tree/release#enable-codelyzer) extension of Visual Studio Code editor.
* After you have created the @Component you need to tell the "sdkAngular" application where the new Component is. Open the `app > navigation > appExamples.ts` file and import the new Angular Component ([example](https://github.com/telerik/nativescript-ui-samples-angular/blob/release/sdkAngular/app/navigation/appExamples.ts#L1)), after that add it to the `AppExampleComponents` array ([example](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/navigation/appExamples.ts#L80))  
* Finally you need to add that "example" the application's "lists". This is handled by a json file which lists the [ExampleItem](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/navigation/exampleItem.ts) of the application. The "examples mock" json can be fond at `app > navigation > mock-exampleItems.ts` ([example](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/navigation/mock-exampleItems.ts#L16-L20))

When adding a folder to the structure of the application you need to set the `subItems` of the json ([example](https://github.com/telerik/nativescript-ui-samples-angular/blob/master/sdkAngular/app/navigation/mock-exampleItems.ts#L213-L233))
Wrapper Dev Assist is a Java program that helps developers author wrappers, by enabling viewing extracted semantics through one click.

The Wrapper Dev Assist is still under development. Feedbacks / bug reports are welcomed.

# Requirements

To run the Wrapper Dev Assist, you need to checkout the following repositories:

* [BigSemanticsWrapperRepository](https://github.com/ecologylab/BigSemanticsWrapperRepository)
* [BigSemanticsService](https://github.com/ecologylab/BigSemanticsService)
* [BigSemanticsJavaScript](https://github.com/ecologylab/BigSemanticsJavaScript)

You should follow the [Conventional Folder Layout](https://github.com/ecologylab/BigSemantics/wiki/Check-out-code-and-set-up-development-environment#wiki-conventional-folder-layout), otherwise the WrapperDevAssist will ask for the paths to these repositories.

# Using Wrapper Dev Assist

## Starting the Wrapper Dev Assist

The program can be started in one of the following ways:

* In command line, first navigate to the folder for the BigSemanticsWrapperRepository repository, then go into folder WrapperDevAssist. Then, run: <code>$ ant run-app</code>.
* In Eclipse, find the WrapperDevAssist project, and run the launch file <code>AssistApp.launch</code>.

The interface is simple: a button that incorporates your changes with one click, and an area that shows logs.

![Image showing the interface of the Wrapper Dev Assist](http://example.com/pic)

## Incorporating Wrapper Changes

Any time when you modified wrappers, click on the button to incorporate your changes. The app will re-compile wrappers into metadata classes, update related dependencies, and launch a local BigSemanticsService so that you can see extracted semantics in a MICE like interface.

The process can take a while (approximately 1 minute in some cases). We are working on improving the speed of compiling wrappers.

## Viewing Extracted Semantics

TBD


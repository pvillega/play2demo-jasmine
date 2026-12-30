# AngularJS and Jasmine tests in Play 2

> **Archived 2013 sample, kept for reference.** This project dates from January 2013 and targets Play 2.0.4, sbt 0.11.3, AngularJS 1.0.3 and sbt-jasmine-plugin 0.7. It is not maintained and will not build with current tooling as is.

This sample uses AngularJS on the front end with Play Framework as the backend, and runs Jasmine tests for the JavaScript as part of `play test`. The app is based on the to-do example from the AngularJS tutorial.

I wrote about it on my blog: [Executing Jasmine Tests in Play 2.0.4](https://perevillega.com/posts/2013-01-26-executing-jasmine-tests-in-play-2-dot-0-4/).

## How it works

Jasmine runs through the [sbt-jasmine plugin](https://github.com/guardian/sbt-jasmine-plugin) from the Guardian. `project/Build.scala` makes the `test` task depend on the `jasmine` task, so `play test` runs the JavaScript tests first and then the Play tests. The tests themselves are minimal; they only show that the setup works.

Angular templates live in the `public` folder because Angular loads them itself. Play acts as a simple backend with a minimal UI defined in Scala templates.

The app's AngularJS code lives in `app/assets/javascripts` so Play's default minifier processes it. Minification renames function parameters, so the controllers, services and config blocks declare their dependencies with the array notation.

## Known issues

I couldn't get the end-to-end tests to run through Jasmine. The likely alternative is a Play Selenium test, as described in [this post by Paul Hammant](https://paulhammant.com/2012/04/09/testing-knockout-and-angular-with-selenium2/).

## Ideas that were never done

- Make the app look nicer with some CSS.
- Load the AngularJS controllers with RequireJS.

## Resources

- [AngularJS 1.0.3 documentation](https://code.angularjs.org/1.0.3/docs/)
- [AngularUI](https://angular-ui.github.io/)

## License

Released under the [MIT License](LICENSE). Copyright (c) 2013 Pere Villega.

The bundled AngularJS, angular-mocks and jQuery files keep their own MIT licenses, stated in their headers.

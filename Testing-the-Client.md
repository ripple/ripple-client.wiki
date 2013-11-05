# Karma the Test Runner

Karma is used to run a web server that automates the testing process for the client app. By running the server and visiting it using a web browser the app can be tested on all supported desktop and mobile browsers.

## Setting up Karma

Karma reads its configuration and pulls in all its dependencies from `karma.conf.js`, the file used to start the karma server. Run `karma start` with the path to the karma config file.

    karma start test/karma.conf.js

Starting the Karma server should open a page in your default browser and run the test suite.

    
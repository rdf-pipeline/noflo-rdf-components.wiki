All noflo-rdf-components should have unit tests covering both the expected paths and error paths.  For testing, we are currently using the [Mocha library](https://mochajs.org/) with the [Chai assertion library](http://chaijs.com/), and [Sinon.JS](http://sinonjs.org/) spies and stubs.  We are using the Istanbul library to track code coverage. 

To get started the first time, install mocha and Istanbul if you have not already done so: 
    
    sudo npm install -g mocha
    sudo npm install -g istanbul

Next, check out the noflo-rdf-components repository and install its dependent components: 
    
    git clone https://github.com/rdf-pipeline/noflo-rdf-components.git
    cd noflo-rdf-components
    npm install 

At this point, you are ready to run mocha: 
    
    cd noflo-rdf-components
    mocha

This should execute the current test suite of tests, located in the noflo-rdf-components/tests directory. To run a single test: 
    
    mocha test/<test file>

To see the code coverage of the tests, run Istanbul and bring the results up in your preferred browser: 
       
    cd noflo-rdf-components
    istanbul cover _mocha -- -R spec
    open coverage/lcov-report/index.html 

## Developing Tests

Node.js and Mocha are incredibly flexible.  However, following some conventions makes it easier to support our code base.  This section describes the recommendations on developer conventions.

### Test File Naming Conventions

Noflo-rdf-component tests should be created with the name of the component being tested, followed by the name of the framework it is intended to run with.  For instance, the test for base-node.js is named test/base-node-mocha.js in the current test suite.    There should be a one to one component-to-unit test file match.  If you extend component, please update its unit test.  If you write a new component, please create the unit test at the same time.

### Test Assertions

Although Mocha allows you to use any assertion library you want, for this project, we are standardizing on the [Chai assertion library](http://chaijs.com/).  Chai is widely recognized as one of the most complete and most flexible of the BDD/TDD driven assertion libraries available today.  Its capabilities include support for natural language style checks, support for promises, integration with Sinon spies, extensibility with custom plugins, and more. 

Chai provides multiple ways to write the same check - [assert](http://chaijs.com/api/assert/), [expect](http://chaijs.com/api/expect/), and [should](http://chaijs.com/api/should/) APIs. 
To get the benefits of natural language and more self-documenting code, where possible, the order of preference is to use the BDD APIs - should and expect API first.  The assert API, although classic in computer science, is the least natural language like, so should be used sparingly for support reasons. 

The [base-node-mocha.js](https://raw.githubusercontent.com/rdf-pipeline/noflo-rdf-components/master/test/base-node-mocha.js) file provides a fairly simple test suite with examples of many of the common Chai assertions. 

### Test Spies and Stubs

The [Sinon.JS](http://sinonjs.org/) provides good support for test spies and stubs, along with other features we may wish to adopt as needed such as mocks, fake timers, and fake XHR/Servers.


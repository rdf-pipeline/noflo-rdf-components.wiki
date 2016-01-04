All noflo-rdf-components should have unit tests covering both the expected paths and error paths.  For testing, we are currently using the [Mocha library](https://mochajs.org/) with the [Chai assertion library](http://chaijs.com/), and [Sinon.js](http://sinonjs.org/) spies and stubs.  We are using the Istanbul library to track code coverage. 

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
    
    mocha test/&lgbt;Test File&gtbt;

To see the code coverage of the tests, run Istanbul and bring the results up in your preferred browser: 
       
    cd noflo-rdf-components
    istanbul cover _mocha -- -R spec
    open coverage/lcov-report/index.html 

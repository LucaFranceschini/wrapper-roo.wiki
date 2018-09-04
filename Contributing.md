# Instructions
Basic instructions can be found in the [readme](https://github.com/LucaFranceschini/wrapper-roo/blob/master/README.md).

`npm test` runs the linter, the testing framework and gives coverage report.
Single steps can be done with `npm run` followed by one of the scripts in [package.json](https://github.com/LucaFranceschini/wrapper-roo/blob/master/package.json).

# Tests
`test/setup.js` contains test utilities and libraries and should be included in each test suite.

# Tools
The following tools are used in this project:
* [Travis](https://travis-ci.org/) (continuous integration);
* [Mocha](https://mochajs.org/) (testing framework) + [Chai](http://chaijs.com/) (assertions) + [Sinon.js](http://sinonjs.org/) (test utilities);
* [Istanbul](https://istanbul.js.org/) (coverage) + [Coveralls](https://coveralls.io/) (reporting);
* [JavaScript Standard Style](https://standardjs.com/) (linter);
* [Greenkeeper](https://greenkeeper.io/) (npm dependency manager).
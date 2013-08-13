CIRC is written in JavaScript.

### Building from source

1. Clone or fork the git repo.
2. Load the package directory as an unpacked Chrome extension (have to check the "developer mode" checkbox in chrome://extensions).


### Making changes

After you make a change, reload the app. The easiest way to reload the app is to refresh the chrome://extensions page.

If you're having trouble understanding the codebase, be sure to check out the [class diagram](https://docs.google.com/open?id=0B_QFpyJNzF5kb0hUTFhXSXdrVEE).

### Testing

CIRC uses [jasmine](http://pivotal.github.com/jasmine/) for its unit tests. The tests are written in CoffeeScript and look like this:

```javascript
describe("A notice", function() {
    var notice = void 0;
    beforeEach(function() {
      mocks.dom.setUp();
      return notice = new chat.Notice();
    });
    afterEach(function() {
      return mocks.dom.tearDown();
    });
    it("is initially hidden", function() {
      return expect(isVisible()).toBe(false);
    });

    it("becomes visible after prompt() is called", function() {
      notice.prompt("Device detected");
      return expect(isVisible()).toBe(true);
    });

    it("can be manually closed with close()", function() {
      notice.prompt("Device detected");
      notice.close();
      return expect(isVisible()).toBe(false);
    });
}).call(this);
```

Tests can be found in the [/test](https://github.com/noahsug/circ/tree/master/test) directory.

To run CIRC tests, navigate to _file:///path_to_circ/test/test_runner.html_ in Chrome.
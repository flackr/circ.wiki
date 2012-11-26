CIRC uses [jasmine](http://pivotal.github.com/jasmine/) for its unit tests. The tests are written in CoffeeScript and look like this:

```javascript
describe "A notice", ->

  it "is initially hidden", ->
    expect(notice.isVisible()).toBe false

  it "becomes visible after prompt() is called", ->
    notice.prompt "Device detected"
    expect(notice.isVisible()).toBe true

  it "can be manually closed with close()", ->
    notice.prompt "Device detected"
    notice.close()
    expect(notice.isVisible()).toBe false
```
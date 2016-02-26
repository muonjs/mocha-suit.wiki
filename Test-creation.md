### Test declaration vs. Test running

Unlike Mocha's way to test creation (when every *it* call is single testcase checking) Mocha Suit way assumes you to split process to two parts. Test declaration and test run.

The first part is test declaration where you create your own test case by generation MochaSuit class object.
```js
var MochaSuit = require("mocha-suit");
var TestClass = MochaSuit("Operator 'plus'")
   .before(function() {
      _.defaults(this.suit,{
         a: 1,
         b: 2,
         c: 3
      });
   })
   .before(function() {
      this.suit.result = this.suit.a + this.suit.b;
   })
   .it("sum should be equal value 'c'",function() {
      // supposing you use some assertion library like should.js of chai
      this.suit.result.should.be.eql(this.suit.c); 
   });
```
The second part is test run that accomplished by instantiating your created TestClass.
```js
new TestClass() // will succeed
new TestClass({ a: 2, b: 3, c: 5 }) // will succeed
new TestClass({ a: 3, b: 4, c: 10 }) // will fail
```
Dividing testing creation process into two parts gives you opportunity to run conditional tests which becomes very useful sometimes. In the other hand in conjunction with `extend` method it helps you to split different stages of test environment setup process into independent blocks.

For example:
```js
var http = require("http");

var MochaSuit = require("mocha-suit");
var HttpSuit = MochaSuit("HTTP status code check")
   .before(function(done) {
      this.timeout(30000);
      var s = this.suit;
      http.get(s.url,function(res) {
         s.response = res;
         res.on('data',function() {});
         res.on('end',function() {
            done();
         });
      }).on('error',done);
   });

var OKSuit = HttpSuit.extend("OK")
   .it("response statusCode should be eql 200",function() {
      this.suit.response.statusCode.should.be.eql(200);
   });

var NotFoundSuit = HttpSuit.extend("Not Found")
   .it("response statusCode should be eql 404",function() {
      this.suit.response.statusCode.should.be.eql(404);
   });
```

Now you can run as much tests as you want for any URL with no need to repeat HttpClient code in every test.
```js
new OKSuit( { url: "http://yoursite.com/index.html" });
new OKSuit( { url: "http://yoursite.com/basket.html" });
new OKSuit( { url: "http://yoursite.com/showcase.html" });
new NotFoundSuit( { url: "http://yoursite.com/unknown_page_1" });
new NotFoundSuit( { url: "http://yoursite.com/unknown_page_2" });
```
Indeed you can wrap HttpClient as helper method and run it for every testcase with proper argument. But at least you would have to duplicate helper invocation for every test. And for even more complicated test environment it would lead to unclear code. 


### Test context and bulk run

You should notice `suit` property of `this` object inside of `before` and `it` methods. This is test context shared for all test chain within single test run. Visit () page for more details.

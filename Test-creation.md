### Test declaration vs. Test running

Unlike Mocha's way to test creation (when every *it* call is single testcase checking) Mocha Suit way assumes you to split process into two parts. Test declaration and test run.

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
The second part is test run that accomplished by instantiating your declared TestClass.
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
   .it("response statusCode should be equal 200",function() {
      this.suit.response.statusCode.should.be.eql(200);
   });

var NotFoundSuit = HttpSuit.extend("Not Found")
   .it("response statusCode should be equal 404",function() {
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
Indeed you can wrap HttpClient as helper method and run it for every case with proper argument. But at least you would have to duplicate helper invocation for every test. And for even more complicated test environment it would lead to unclear code. 


### Test context and bulk run

You should notice `suit` property of `this` object inside of `before` and `it` methods. This is test context shared for entire test chain within single run (Suit instance). For more info about how this works visit [Using suit context](https://github.com/muonjs/mocha-suit/wiki/Using-suit-context) page. From previous examples you have understood that test context is the way to run the same test with different set of arguments.

Obviously you would like to mark each test run to distinguish them from each other in total result. You can do that by passing description string as first argument:
```js
new OKSuit("Index page", { url: "http://yoursite.com/index.html" });
new OKSuit("Basket page", { url: "http://yoursite.com/basket.html" });
```
It will wrap every test case to personal describe block. So when you run Mocha you will see:
```bash
$ mocha -R spec

    HTTP status code check.
      OK.
        Index page.
          ✓ response statusCode should be equal 200
    HTTP status code check.
      OK.
        Basket page.
          ✓ response statusCode should be equal 200
```

Another bonus of Mocha Suit class object (since it is a function in JavaScript) is ability to use it as test generator.
First of all you don't need to run `new` to create new instance of Suit class. Direct call of Suit class will do it for you with the same set of arguments. So the next pairs of Suit calls do the same things:
```js
// with no describe wrapper
new OKSuit({ url: "http://yoursite.com/index.html" });
OKSuit({ url: "http://yoursite.com/index.html" });

// with describe wrapper
new OKSuit("Index page", { url: "http://yoursite.com/index.html" });
OKSuit("Index page", { url: "http://yoursite.com/index.html" });
```
The second thing is bulk test run, when different context objects passed within array or associative array:
```js
// with no describe wrapper
OKSuit([
   { url: "http://yoursite.com/index.html" }
   { url: "http://yoursite.com/basket.html" }
]);

// with describe wrapper
OKSuit({
   testSet: true, // DON'T FORGET THIS!
   "Index page": { url: "http://yoursite.com/index.html" },
   "Basket page": { url: "http://yoursite.com/basket.html" }
});
```
All these aims to help you code less but pretty.

And final hint. To keep your tests readable, separate all your Suits into different modules as well as run them also in different one. For me the most convenient way to keep my tests is create one module per one logical set of test suits (for ex. one for database querying, one for HTTP calls, one for file management etc.). And every logical test case are run into `tests.js` file which includes all related test calls.

Good luck!
## cradle: A high-level, caching, CouchDB library for Node.js

If you're using CouchDB you should be using cradle. Cradle stands above the other CouchDB libraries in the node.js community: it has a robust LRU (least recently used) cache, bulk document processing, and a simple and elegant API:

//
// Create a connection
//

`var conn = new(cradle.Connection)('http://living-room.couch', 5984, {  `
  `cache: true,`
  `raw: false`
`});`

//
// Get a database
//

`var database = conn.database('newyorkcity');`

//
// Now work with it
//

`database.save('flatiron', {  `
  `description: 'The neighborhood surrounding the Flatiron building',`
  `boundaries: {`
    `north: '28 Street',`
    `south: '18 Street',`
    `east: 'Park Avenue',`
    `west: '6 Avenue'`
  `}`
`}, function (err, res) {`
  `console.log(res.ok) // True`
`});`


## findit: Walk a directory tree in Node.js

A common set of problems that I see on the nodejs mailing list are advanced file system operations: watching all the files in a directory, enumerating an entire directory, etc. Recently, when working on my fork of docco to respect directory structure in the documentation produced I needed such a feature. It was surprisingly easy:

`var findit = require('findit');`

`findit.find('/dir/to/walk', function (file) {  `
  `//`
  `// This function is called each time a file is enumerated in the dir tree`
  `//`
  `console.log(file);`
`});`


## node_redis: Redis client for Node.js

There have been a lot of redis clients released for node.js. The question has become: which client is the right one to use? When selecting an answer to this question for any library you want to look for a few things including: the author, the recent activity, and the number of followers on GitHub. In this case the author is Matt Ranney, a member of the node.js core team. The most recent commit was yesterday, and the repository has over 300 followers.

Redis is really fast, and extremely useful for storing volatile information like sessions and cached data. Lets take a look at some sample usage:

`var redis = require("redis"),  `
    `client = redis.createClient();`

`client.on("error", function (err) {  `
  `console.log("Error " + err);`
`});`

`client.set("string key", "string val", redis.print);  `
`client.hset("hash key", "hashtest 1", "some value", redis.print);  `
`client.hset(["hash key", "hashtest 2", "some other value"], redis.print);  `
`client.hkeys("hash key", function (err, replies) {  `
  `console.log(replies.length + " replies:");`
  `replies.forEach(function (reply, i) {`
      `console.log("    " + i + ": " + reply);`
  `});`
  `client.quit();`
`});`


## node-static: RFC2616 compliant HTTP static-file server module, with built-in caching

I bet you're wondering "What the $%^@ is RFC2616?" RFC2616 is the standards specification for HTTP 1.1, released in 1999. This spec is responsible for outlining how (among other things) files should be served over HTTP. Thus, when choosing a node.js static file server, its important to understand which libraries are standards compliant and which are not: node-static is. In addition, it has some great built-in caching which will speed up your file serving in highly concurrent scenarios.

Using node-static is easy, lets make a static file server in 7 lines of Javascript:

`var static = require('node-static');`

//
// Create a node-static server instance to serve the './public' folder
//
`var file = new(static.Server)('./public');`

`require('http').createServer(function (request, response) {  `
  `request.addListener('end', function () {`
    `//`
    `// Serve files!`
    `//`
    `file.serve(request, response);`
  `});`
`}).listen(8080);`


## optimist: Light-weight option parsing for Node.js

One of the great things about node.js is how easy it is to write (and later publish with npm) simple command-line tools in Javascript. Clearly, when one is writing a command line tool one of the most important things is to have a robust command line options parser. Our library of choice for this at Nodejitsu is optimist by substack.

_### Lets take a look at a sample CLI script reminiscent of FizzBuzz:_

`#!/usr/bin/env node`
`var argv = require('optimist').argv;`

`if (argv.rif - 5 * argv.xup > 7.138) {  `
  `console.log('Buy more riffiwobbles');`
`}`
`else {  `
  `console.log('Sell the xupptumblers');`
`}`
`Using this CLI script is easy:`

`$ ./node-optimist.js --rif=55 --xup=9.52`


`$ ./node-optimist.js --rif 12 --xup 8.1`

Sell the xupptumblers
This library has support for -a style arguments and --argument style arguments. In addition any arguments passed without an option will be available in argv._. For more information on this library check out the repository on GitHub.



## xml2js: Simple XML to Javascript object converter

Writing clients in node.js for APIs that expose data through JSON is almost too easy. There is no need for a complex, language-specific JSON parsing library that one might find in languages such as Ruby or Python. Just use the built-in Javascript JSON.parse method on the data returned and voila! you've got native Javascript objects.

But what about APIs that only expose their data through XML? You could use the native libxmljs module from polotek, but the overhead of dealing with individual XML nodes is non-trivial and (in my opinion) can lead to excess complexity. There is another, simpler option: the lesser known xml2js library available on npm and GitHub.

Lets suppose that we had some XML (/me dies a little inside):

`<?xml version="1.0" encoding="UTF-8"?>  `
`<root>  `
  `<child foo="bar">`
    `<grandchild baz="fizbuzz">grandchild content</grandchild>`
  `</child>`
  `<sibling>with content!</sibling>`
`</root>  `
`Parsing this using xml2js is actually surprisingly easy:`

`var fs = require('fs'),  `
    `eyes = require('eyes'),`
    `xml2js = require('xml2js');`

`var parser = new xml2js.Parser();`

`parser.on('end', function(result) {  `
  `eyes.inspect(result);`
`});`

`fs.readFile(__dirname + '/foo.xml', function(err, data) {  `
  `parser.parseString(data);`
`});`
`The output we would see is:`

`{`
  `child: {`
    `@: { foo: 'bar' },`
    `grandchild: {`
      `#: 'grandchild content',`
      `@: { baz: 'fizbuzz' }`
    `}`
  `},`
  `sibling: 'with content!'`
`}`

If you haven't already noticed, xml2js transforms arbitrary XML to JSON in the following way:

All entity tags like <child> become keys in the corresponding JSON.
Simple tags like <sibling>with content</sibling> become simple key:value pairs (e.g. sibling: 'with content!')
More complex tags like <child>... and <grandchild>... become complex key:value pairs where the value is an Object literal with two important properties:
@: An Object representing all attributes on the specified tag
#: Any text content for this XML node.
This simple mapping can greatly simplify the XML parsing logic in your node.js application and is worth checking out if you ever have to deal with the three-headed dog we all love to hate.
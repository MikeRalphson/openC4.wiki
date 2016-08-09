# Welcome to the openC4 wiki!

A javascript SDK for the Channel 4 PMLSD (Programme Metadata Library Services for Devices) API

### JS

* [api.js](https://raw.githubusercontent.com/Mermade/openC4/master/c4Api/c4Api.js)

### Swagger (OpenAPI spec)
* [swagger.json](https://raw.githubusercontent.com/Mermade/openC4/master/c4Api/swagger.json)
* [Swagger UI](http://mermade.github.io/swagger/index.html?url=https://raw.githubusercontent.com/Mermade/openC4/master/c4Api/swagger.json)
* [![Swagger Badge](http://dgrechka.net/swagger_validator_content_type_proxy.php? url=https%3A%2F%2Fraw.githubusercontent.com/Mermade/openC4/master/c4Api/swagger.json)](https://online.swagger.io/validator?url=https%3A%2F%2Fraw.githubusercontent.com/Mermade/openC4/master/c4Api/swagger.json)

#### Example of using the API with the [Open Nitro Engine](http://github.com/mermade/bbcparse) and [jgeXml Xml2Json](http://github.com/mermade/jgexml)

````javascript
var c4 = require('./c4Api/c4Api.js');
var nitro = require('bbcparse/nitroSdk.js');
var xml2j = require('jgexml/xml2json.js');

var query = nitro.newQuery();
query.add(c4.commonPlatformC4,'',true);

var options = {};
options.Accept = 'application/xml';
options.api_key_name = 'apikey';
nitro.make_request(c4.host,c4.getAtoz2('A'),process.env.C4_API_KEY,query,options,function(obj){
    var json = xml2j.xml2json(obj);
    console.log(JSON.stringify(json,null,2));
});
````

### Documentation

[[OpenWhisk API Reference|https://console.ng.bluemix.net/apidocs/98-ibm-bluemix-openwhisk?&language=node#introduction]]

#### Action 

    /**
      * @param Whisk actions accept a single parameter, which must be a JSON object.
      *
      * @return must be a JSON object.
      */
    function main(params) {	
    	return new Promise(function(resolve, reject) {
    		var http = require("https");
    		var options = {
    		  "method": "GET",
    		  "hostname": "sheets.googleapis.com",
	    	  "path": "/v4/spreadsheets/spreadsheet-id/values/%27sheet-name%21A:K?key=your-apikey&majorDimension=ROWS",
    		  "headers": {  }
	    	};		
    		var req = http.request(options, function (res) {
    		  console.log('statusCode:', res.statusCode);
      		  console.log('headers:', res.headers);  		  
    		  var chunks = [];
    		  res.on("data", function (chunk) {
    		    console.log(chunk);
    		    chunks.push(chunk);
    		  });
    		  res.on("end", function () {
    		    var body = Buffer.concat(chunks);
    		    console.log(body.toString());		    
    		    resolve({ "message": JSON.parse(body) });		    
    		  });		 
    		});		
    		req.on('error', (err) => {
    		   	console.log("Error", err);
              	reject(err);
    		});		
    		req.end();		
    	});
    }

### Example Application

https://github.com/IBM-Bluemix/openwhisk-slackapp


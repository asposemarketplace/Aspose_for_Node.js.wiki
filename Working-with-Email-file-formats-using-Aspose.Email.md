In order to work with email formats using Aspose Cloud SDK for Node.js, please read below articles for more information.

## Converting Email to Other Formats

* Set the base product **URI**, **App SID**, **App Key** and output location. 
* Upload the input email file.
* Create an object of the Converter class and call the convert method.

Following is the complete code.

<pre>
var AsposeCloud = require('../lib/aspose-cloud');
var AsposeStorage = require('../lib/aspose-storage');
var AsposePdf = require('../lib/aspose-email');

var AppSID = '3395ba5c-****';
var AppKey = 'e8dd1b027****';

var BaseProductUri = 'http://api.aspose.com/v1.1/';

var config = {'appSID':AppSID,'appKey':AppKey,'baseURI':BaseProductUri};
var aspose = new AsposeCloud(config);


# Create object of converter
var email = aspose.Email();
email.convert('path/to/EmailTest.eml','msg',function(data){ fs.writeFile("path/to/EmailMsgs.msg", data); });
</pre>

## Download Attachment from Email

* Set the base product **URI**, **App SID**, **App Key** and output location.
* Upload the input email file.
* Create an object of the Document class and call the getAttachment method.

Following is the complete code.

<pre>
var AsposeCloud = require('../lib/aspose-cloud');
var AsposeStorage = require('../lib/aspose-storage');
var AsposePdf = require('../lib/aspose-email');

var AppSID = '3395ba5c-****';
var AppKey = 'e8dd1b027****';

var BaseProductUri = 'http://api.aspose.com/v1.1/';

var config = {'appSID':AppSID,'appKey':AppKey,'baseURI':BaseProductUri};
var aspose = new AsposeCloud(config);


# Create object of converter
var email = aspose.Email();
email.getAttachment('path/to/EmailTestAttachment.eml','readme.txt',function(data){ fs.writeFile("path/to/readme.txt", data); });
</pre>

## Retrieve Email Message Properties

* Set the base product **URI**, **App SID**, **App Key** and output location.
* Upload the input email file.
* Create an object of the Document class and call the getProperty method.

Following is the complete code.

<pre>
var AsposeCloud = require('../lib/aspose-cloud');
var AsposeStorage = require('../lib/aspose-storage');
var AsposePdf = require('../lib/aspose-email');

var AppSID = '3395ba5c-****';
var AppKey = 'e8dd1b027****';

var BaseProductUri = 'http://api.aspose.com/v1.1/';

var config = {'appSID':AppSID,'appKey':AppKey,'baseURI':BaseProductUri};
var aspose = new AsposeCloud(config);


# Create object of converter
var email = aspose.Email();
email.getEmailProperty('path/to/EmailTest.eml','Subject',function(data){ console.log(data) });
</pre>

## Change Email Message Properties

* Set the base product **URI**, **App SID**, **App Key** and output location.
* Upload the input email file.
* Create an object of the Document class and call the setProperty method.

Following is the complete code.

<pre>
var AsposeCloud = require('../lib/aspose-cloud');
var AsposeStorage = require('../lib/aspose-storage');
var AsposePdf = require('../lib/aspose-email');

var AppSID = '3395ba5c-****';
var AppKey = 'e8dd1b027****';

var BaseProductUri = 'http://api.aspose.com/v1.1/';

var config = {'appSID':AppSID,'appKey':AppKey,'baseURI':BaseProductUri};
var aspose = new AsposeCloud(config);


# Create object of converter
var email = aspose.Email();
email.setEmailProperty('path/to/EmailTest.eml','Subject','Testing Subject',function(data){ console.log(data) });
</pre>
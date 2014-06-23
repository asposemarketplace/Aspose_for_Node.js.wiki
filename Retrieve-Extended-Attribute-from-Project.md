This example allows you to retrieve Extended Attribute information using Aspose.Tasks for Cloud API in your applications.
The following Aspose.Tasks for Cloud REST API resource has been used in the examples: [extendedAttributes]
(http://docs.aspose.com:8082/docs/display/taskscloud/extendedAttributes)

* Set the base product **URI**, **App SID**, **App Key** and output location. 
* Upload the input file to aspose cloud storage.
* Create an object of the tasks class.

Following is the complete code.

<pre>
var AsposeCloud = require('../lib/aspose-cloud');
var AsposeStorage = require('../lib/aspose-storage');
var AsposeTasks = require('../lib/aspose-tasks');

var AppSID = '3395ba5c-****';
var AppKey = 'e8dd1b027****';

var BaseProductUri = 'http://api.aspose.com/v1.1/';

var config = {'appSID':AppSID,'appKey':AppKey,'baseURI':BaseProductUri};
var aspose = new AsposeCloud(config);


# Create object of tasks
var tasks = aspose.Tasks();
tasks.getExtendedAttribute('path/to/Project.mmp',1,function(data){ console.log(data); });
</pre>
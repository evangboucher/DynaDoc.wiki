# DyModel #

DyModel is DynaDoc's model API. DyModel allows DynaDoc to use a schema created by you to in turn create a DynamoDB table representing that schema. The DyModel object also exposes Joi validation methods so that objects can be validated against the provided table schema.

This Wiki page shows the methods and examples to using DynaDoc's model feature.

## Getting Started ##

DyModel is used to represent what a table should look like in DynamoDB. DyModel is reliant upon the Joi validation library. A Joi schema is parsed and used to create a DynamoDB table. 

It is recommended that you create a single DynaDoc instance and export it as a module for other DynaDoc models to reference. 

```javascript
//File: DynaDoc.js
//Requires the AWS-SDK
var AWS = require('aws-sdk');

/*
Here you may need to include Secrete keys if running outside of EC2.
Otherwise you can assign a DynamoDB role to EC2 instances.

Example Config with keys (These keys are not valid. Replace with your valid keys):
{
    "accessKeyId": "djakAKJDiwjskJSAKSHWnSK",
    "secretAccessKey": "maskhakJSlKJHSHFLK/SHJFKLHSKLDJSKHFKLSHfwn",
    "region": "us-east-1"
}
*/
AWS.config.update({'region':'<YOUR REGION HERE>'});
var DynaDoc = require('dynadoc');
DynaDoc.setup(AWS);

module.exports = DynaDoc;

```

If the below code was in a file called dynaTable1.js, the DynaDoc client and model could be exported and required wherever this specific client is needed.

```javascript
//File: dynaTable1.js

//Require the DynaDoc object from the above example.
var DynaDoc = require('./DynaDoc');
var Joi = DynaDoc.getJoi();

//The table name string.
var tableName = "MyNewTable";

//Using Joi you can create a schema
var testSchema = Joi.object().keys({
    "PrimaryHashKey": Joi.string(),
    "PrimaryRangeKey": Joi.number().integer(),
    "GlobalSecondaryRange": Joi.string(),
    "GlobalSecondaryHash": Joi.string(),
    "LocalSecondaryIndex": Joi.string(),
    "timestamp": Joi.array().items({
        "time": Joi.date(),
        "value": Joi.number().integer()
    })
});

//This creates a new DynaDoc Client that contains a model (15 and 13 are default table read and write throughput)
var dynaTable1 = DynaDoc.createClient(tableName, testSchema, 15, 13);

//For any schema, you must specify which key is the primary key and if there is a range key (leave out if no rang key).
dynaTable1.ensurePrimaryIndex("PrimaryHashKey", "PrimaryRangeKey");

//This tells DynaDoc that the item GlobalSecondaryHash is a new Global Index.
//                      Index Hash Name (from schema), Range Name,         read, write, IndexName (As it will appear in DynamoDB)
dynaTable1.ensureGlobalIndex("GlobalSecondaryHash", "GlobalSecondaryRange", 5, 4, "GlobalIndex-index");

//Create a local index (Always share primary Hash Key):
dynaTable1.ensureLocalIndex("LocalSecondaryIndex", "LocalIndexRange-index");

/*
Create the schema in the table. The param is a boolean to ignore and not create a new table if it already exists.
This is an async call (DynamoDB returns instantly). DynaDoc does not hold a lock or anything. It is currently
your responsibility to ensure that the table is active (not in the creating state) before making other
calls to the DynamoDB table. DynaDoc provides a isTableActive() method that will return the status of
the table as a boolean (True if active, false otherwise).
*/
dynaTable1.createTable(true); //Returns a promise with response from DynamoDB

//Now anywhere this file is required, it will represent the DynaDoc client and model for this table.
module.exports = dynaTable1;
```

Now everwhere you require the model in file dynaTable1.js you will get that object with its schema and table. You can then use the standard DynaDoc API as well as use validation methods for the schema.

---

## Methods ##

Below is a list of methods for the DyModel API.

### ensurePrimaryIndex() ##

Ensures that the table (DyModel) uses the given arguments as the primary index.

```javascript
/**
Create the primary Index. You must call this and call it first!
@param hashKey (String): The name of your hashkey in your Joi model.
@param rangeKey (String): The name of the range key in your Joi model (optional)
   Leave as Undefined if you do not want to specify a range Key
**/
dynaClient.ensurePrimaryIndex("<MyHashKeyName>", "<MyRangeKeyName>");
```
---

### ensureGlobalIndex() ###

Ensures that a global index for the given arguments will exist in the given table. This will add a global index to the tablePayload. If createTable() has not yet been called on this table, then this method will prepare the index for the createTable() method. If createTable() method was already called, then this will prepare the index to be added after the table creation. IE. You can then use updateTable() to create the index (note that this may take additional time, even several minutes).

```javascript
/**
Ensures that a global index or the indexObject passed in will be created.
@param hashKey (String): The name of your hashkey in your Joi model.
@param rangeKey (String): The name of the range key in your Joi model (optional)
   Leave as Undefined if you do not want to specify a range Key
@param readCapacity (Integer): Read throughput for DynamoDB index.
@param writeCapacity (Integer): The write throughput for DynamoDB index.
@param indexName (String; Optional): The name that you want to refer to this index as.
@param options (Object; Optional): Additional options for this specific index. Options Include:
   - ProjectionType: KEYS_ONLY | INCLUDE | ALL
   - NonKeyAttributes: Array of Strings when Project is INCLUDE.
       Strings are the attribute names to project into the index.
**/
dynaClient.ensureGlobalIndex("<MyGlobalHashKeyName>", "<MyGlobalRangeKeyName>", 10, 11, "<MyIndexName>", {"ProjectionType": "ALL");
```
---

### updateGlobalIndex() ###

Function to update the throughput of a global index. This adds the necessary details to the tablePayload, but you must still call updateTable() to push the changes to the table. 

```javascript
/**
Update the read and write capacity of an index.
Adds the update object to the GlobalIndex TablePayload for the update call.
You will still need to call updateTable() and wait for the table to be
active.
@param indexName (String): The name of the index in DynamoDB.
@param readCapacity (integer): The new set provisioned read throughput for this index.
@param writeCapacity (integer): The new set provisioned write throughput for this index.
**/

//Update the global index read and write capacity.
dynaClient.updateGlobalIndex("<MyGlobalIndexName>", 5, 4);
```
---

### deleteIndex() ###

This function will delete the given global index name from the DynamoDB table. This function will create the necessary information for the deletion and add it to the tablePayload object. You will need to call updateTable() in order to push the table changes.

```javascript
/**
Delete a global index.
This modifies the table Payload. updateTable will need to be called
before changes can take affect.
@param indexName (String): Name of the index to delete.
**/
dynaClient.deleteIndex("<MyGlobalIndexName>");
```

### ensureLocalIndex() ###

Ensures that a local index with the given name and range key exists in the table. Only works with create table. update table does not work yet.

```javascript
/**
Ensures that a secondary local index or the indexobject passed in will be
created. The hashKey is always the primary hash key. THis means that the primary
index must be ensured before any local indexes.

@param rangeKey (String): The name of the range key in your Joi model (optional)
   Leave as Undefined if you do not want to specify a range Key
@param indexName (String): The name you want to refer to this index as.
@param options (Object; Optional): Additional options for this specific index. Options Include:
   - ProjectionType: KEYS_ONLY | INCLUDE | ALL
   - NonKeyAttributes: Array of Strings when Project is INCLUDE.
       Strings are the attribute names to project into the index.
**/
dynaClient.ensureLocalIndex("<MyRangeKeyName>", "<LocalIndexName>", {"ProjectType": "INCLUDE", "NonKeyAttributes":["timestamp"]);
```
---

### setTableThroughput() ###

Adds the new table throughput to the tablePayload object. You must call updateTable() to make changes to the DynamoDB table (See updateTable() for details). 

```javascript
/**
@param readThroughput (integer): Sets the read throughput for the table payload.
@param writeThroughput (integer): Sets the write throughput for the table payload.
**/
//Creates the throughput object as 10 and 15 for read and write capacity.
dynaClient.setTableThroughput(10, 15);
```
---

### getThroughput() ###

Returns the current tableThroughput for the DynaDoc client object. This does not query the table, but uses what is stored locally.

```javascript
var throughputObject = dynaClient.getThroughput();
//Prints out the read and write throughput.
console.log('The Read throughput is: ' + throughputObject.ReadCapacityUnits);
console.log('The Write throughput is: ' + throughputObject.WriteCapacityUnits
```
---
### isTableActive() ###

Checks if the table is in the active state.

```javascript
/**
@returns promise: resolves to a boolean: True if the table is active, false otherwise.
**/
dynaClient.isTableActive().then(function(res) {
  if (res) {
    //The table is active...
  }
});
```
---

### createTable() ###

After you have called all the ensure methods that you would like (or setThroughput methods), you can call createTable to try and create the table. If the table already exists, an error is thrown and a new table is not created. If the table does not exist, the method should create your table and will return immediately. It will be up to you to ensure that you do not make any calls to the table until it is in the active state. The amount of time it will take is dependent upon the size of table throughput you are requesting. You can use isTableActive() to figure out if a table is active.

```javascript
/**
REQUIRED
Given this model, create the table. This function will create the DynamoDB table that
this model represents.

DynamoDB will create the table Asynchronously. You must wait for the table
to go from inactive states to active states (IE. from Creating, to Active).
DynaDoc does not currently do this. We give you a function to check if the
table is ready. dynaClient.isTableActive();

If the table already exists a "ResourceInUseException" will be thrown.
You can check this by catching the error and looking at the "code" property.

@param ignoreAlreadyExist (Boolean): True if you want to ignore already exist errors, false otherwise.
**/
//Ignores already created errors.
dynaClient.createTable(true);
```
---

### updateTable() ###

Given the previous ensure methods and set throughput methods, this function will push all the new updates to the table. If the table is already not in an active state then this method will throw the error. This method will return immediately upon a successful call. Once updateTable() is called, then the pending changes from other DynaDoc methods will be pushed to the table. The table will enter the Updating state. No further changes can be made until the table returns to the active state (typically anything not using the indexes being updated will still be functional).  It is your responsibility to ensure that the table is in an active state before making any calls to it (otherwise you will get errors).

You must call describeTable() once the table returns to the active state in order to use the index or to know if it was deleted.

```javascript
/**
Given the current PayloadObject, update the table.

After a table update (once the table is updated and has entered the Active state), you must call describeTable() again.
If you do not call describe table, DynaDoc may not know about the new index you have added or deleted and
will not be able to use it.
**/
dynaClient.updateTable();
```
---


### getTablePayload() ###

Returns the current tablePayload. This is the object that will be sent to DynamoDB after either the createTable() or updateTable() methods are called. 

```javascript
var tablePayload = dynaClient.getTablePayload();
//This will print the table payload to the console.
console.log(JSON.stringify(tablePayload, null, 4));
```

---
###toSimpleObject()###

Returns the DynaClient object as a smaller human friendly object. Good for simple debugging or sanity checks.

```javascript
//Prints the DynaClient object to the console.
console.log( JSON.stringify( dynaClient.toSimpleObject(), null, 4));
```

---

##buildSmartUpdate(newObject, options)##

Creates a new smartUpdate builder which can then build a DynamoDB update query. 

```javascript
/**
Creates a new SmartUpdate object that the user can then build their smart
payload with. Utilizes the new UpdateExpression attribute for DynamoDB.
Every call returns the SmartUpdate object to allow for chaining.

This method requires that the DyModel procedure is used.

@param newObject (Object): The update object that will be used to update the item.
    Note that not all fields in this object will be used to update the item.
@param options (Object): Standard update options for DynamoDB.
    - ReturnValues: 'NONE' | 'ALL_OLD' | 'UPDATED_OLD' | 'ALL_NEW' | 'UPDATED_NEW'
    - ReturnConsumedCapacity: 'INDEXES | 'TOTAL' | 'NONE'
    - ReturnItemCollectionMetrics: 'SIZE' | 'NONE'
**/
/*
The object we will use to update DynamoDB table document.
In this case CustomerID is the primary hash key (no range key).
Note: That though we pass this in, only fields which we apply
builder functions too will be used. Other fields are ignored.
*/
var newObject = {
   "CustomerID": "Test5",
   "updateValue": updateValue,
   "timestamp": [{
   "time": "2015-08-11T21:31:45.449Z",
        "value": timeStampValue
   }],
   "updateSet": dynaTable2.createSet([4, 3, 2, 1]),
   "newList": [1, 2, 3, 4],
   "newValue": 22
};


//Create a new builder for the object.
var builder = dynaTable2.buildSmartUpdate(newObject, {
   "ReturnValues": "ALL_NEW"
});
/*
Add updateValue to the current table 'updateValue' set a newValue to 22, 
and append the whole timestamp array to the front of what is in the DynamoDB table.
*/
builder.add('updateValue').set('newValue').set('timestamp', {AppendToFront: true});
//.send() returns a promise for the updateItem response from DynamoDB table.
builder.send().then(function(res) { console.log("Update Success! " + res);});
```

The updateBuilder functionality is very powerful and is a future that will be continually developed. Below are the current list of features and functions available for users.

###add(key, options)###

The add function follows the AWS specification for ADD action in the updateExpression. This is best used with integer values and sets (not lists!). You should visit the AWS documentation for the updateExpression feature for more information: [AWS UpdateExpression Actions](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.Modifying.html#Expressions.Modifying.UpdateExpressions.ADD)  

###set(key, options)###

Set is probably the most diverse action for DynaDoc. It allows you to set an integer and/or list items as well as sets. 

A simple example to push a single attribute 
```javascript
/*
Sets the field integerField in the newObject passed in (IE.Prepares that 
field to be pushed to the database). After this call the database will
eventually (unless you have strong consistency set on the table) be 
integerField: 22
*/
var builder = dynaClient.buildSmartUpdate({integerField: 22});
var result = yield builder.set('integerField').send();
```

Set has several options to better handle list data types.

```javascript
/*
Creates a new smart Update builder with the an object with a newList key/value. 
Sets the new list to be created if it does not already exist. If it does already exist,
then nothing new is done.
Other options:
    -IgnoreMissing: If true, ignores if an action is taken on a key and the
       key is not present. Default: false
    - AppendToFront: true | false   [Defaul: false] : Append the given values
     to the front of a list.
    - Index (integer): The index that the value in the array will replace.
    - setIfNotExist (Boolean): True to use if_not_exists() method. Overrides
       AppendToFront Option. If it already exists, no change is made to the database.

*/
yield dynaClient.buildSmartUpdate({newList: [2]}).set("newList", {IfNotExist: true}).send();


/*
Appends to the front the value of 4 onto the newList item previously made and 
pushes it to the database table. If the AppendToFront option is not provided,
then the item is always added to the end of the list.
*/
yield dynaClient.buildSmartUpdate({newList: [4]})
   .set('timestamp', {
      AppendToFront: true
   })
   .send();

```

To set Items which are not lists, you simply reference them as you would a list with options you want.
```javascript
//Create a new builder object with the given object.
var builder = dynaClient.buildSmartUpdate({"myString": "hello", "otherString": "yes", "numberValue": 5});

//This tells the builder to use the myString and numberValue in the update payload.
builder.set('myString').set("numberValue");

//send() returns a Q promise to the DynamoDB response.
builder.send().then(function(res) { 
   console.log('The dynamoDB response to the update: ' + res);
}, function(err){console.log(err)});
```

###remove(key, options)###

Remove is used to remove a key or element from a list. If you are utilizing DynamoDB sets then you will need to use deleteKey() instead of remove. 

Basic Examples:

```javascript
/**
Remove items from a root Array/List.
If you are using a DynamoDB set object, you must use Delete to remove Items
from the set.

@param options (Object): Options to be used for the remove call.
   - LowerBounds (Integer): If the key is an array, you can specify what element to remove.
       This is the lower bounds (inclusive). Specify only this to delete one item.
   - UpperBounds (Integer): If the item is an array, you can speficy the upper bounds. All
       elements within the lower and upper bounds will be removed.
   -IgnoreMissing: If true, ignores if an action is taken on a key and the
              key is not present. Default: false
**/

var myItem = {
  test: "string",
  it: 23,  //Primary Hash Key
  NumberVal: 110 //Primary Range Key
};
//Build a new smart Update builder with myItem as the object to build from.
var builder = dynaClient.buildSmartUpdate(myItem);
//Call remove to remove the test field from the object, and send() to commit it to the database.
builder.remove("test").send();

```

Remove has a few options to better support array types (lists).

```javascript
/**
Assume that DynamoDB is storing this "myItem" object in the database with 
OldArray = [0, 1, 2, 3, 4, 5, 6];
it:  //Primary Hash Key
NumberVal: //Primary Range Key
**/
var myItem = {
  test: "string",
  it: 23,  
  NumberVal: 110, 
  OldArray: []
};

//Build a new smart Update builder with myItem as the object to build from.
var builder1 = dynaClient.buildSmartUpdate(myItem);

//Remove whatever item is in position 0 in the database OldArray attribute.
builder1.remove("OldArray", {LowerBounds: 0}).send();

var builder2 = dynaClient.buildSmartUpdate(myItem);

//Remove every item in the OldArray attribute list between index 2(inclusive) and 4 (inclusive)
builder2.remove("OldArray", {LowerBounds: 2, UpperBounds: 4}).send();

//After the async call is successfully completed, OldArray should contain [1,5,6]
```
---
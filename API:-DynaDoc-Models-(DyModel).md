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
testData.t1Schema = Joi.object().keys({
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
var dynaTable1 = DynaDoc.createClient(tableName, testData.t1Schema, 15, 13);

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

Ensures that a global index for the given arguments will exist in the given table. Currently this only works with createTable(). UpdateTable is a future feature which is not yet implemented.

```javascript
/**
Ensures that a global index or the indexobject passed in will be created.
@param hashKey (String): The name of your hashkey in your Joi model.
@param rangeKey (String): The name of the range key in your Joi model (optional)
   Leave as Undefined if you do not want to specify a range Key
@param readCapacity (Integer): Read throughput for DynamoDB index.
@param writeCapacity (Integer): The write throughput for DynamoDB index.
@param indexName (String): The name that you want to refer to this index as.
**/
dynaClient.ensureGlobalIndex("<MyGlobalHashKeyName>", "<MyGlobalRangeKeyName>", 10, 11, "<MyIndexName>");
```
---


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
**/
dynaClient.ensureLocalIndex("<MyRangeKeyName>", "<LocalIndexName>");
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

Given the previous ensure methods and set throughput methods, this function will push the new updates to the table. If the table is already not in an active state then this method will throw the error. This method will return immediately. It is your responsibility to ensure that the table is in an active state before making any calls to it (otherwise you will get errors).

```javascript
/**
Given the current PayloadObject, update the table.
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

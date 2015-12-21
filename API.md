# DynaDoc API 

Below is the list of javascript API for DynaDoc. The API will primarily use comments from the source. This will also include an example of how it can be used.

It is highly encouraged that you check out the DyModel API as well. DyModel is DynaDoc's partial ORM structure which allows for a lot more features and functionality (including smartUpdateBuilder(), createTable(), updateTable(), etc.).

NOTE: DynaDoc API is not yet stable. There will be many changes and additions to the API over the next several weeks. It will not be considered stable until version 1.0.0 is released.

##Error Handling##

DynaDoc will throw errors that it encounters. If DynamoDB returns an error, it is throw from DynaDoc. If the AWS-SDK throws and error, it will be thrown up to you. DynaDoc currently does not catch nor suppress any errors (unless specified in a method parameter). DynaDoc does not do any validation against passed in parameters (though I may implement this later). It will be your responsibility to make sure that the data passed to DynamoDB is valid.

---
##Factory##

```javascript
var DynaDoc = require('dynadoc');
/**
Factory function. By creating a new one, you can simply
use the DynamoDB DocumentClient from the AWS SDK attatched as
dynaClient.dynamoDoc 
You can call describeTable at any time to update DynaDoc's 
description of the table.
@param tableName (String): The string name of the table to parse.
@param model (Object): Joi schema that represents the Table Object. [Optional]
@param readThroughput (integer): The number of read unites for this table.  [Optional]
@param writeThroughput (integer): The number of write units for this table. [Optional]

@returns DynaClient (Object): The client for communicating with this table.
**/
/*
Setup must be called before createClient. It only needs to be called once with
a valid AWS object.
*/
DynaDoc.setup(AWS);
//dynaClient is a new client for the TableName provided.
var dynaClient = DynaDoc.createClient('<YourTableName>');
```

Factory will create a new DynaClient for the table.

---


##DynaDoc Smart Functions ##

Smart functions are the heart of DynaDoc. They generate the payload and everything that is necessary to make a query to DynamoDB. In order to use smart functions the describeTable() method must be finished first.

Before using smart functions please make the following call as soon as you create a dynaClient or table. If you use DyModel's createTable() from a Joi schema then you will not need to call describeTable.
```javascript
/**
 Describe a table to use smart Functions.
@param TableName (String): The name of the table for DynaDoc to use.
**/
dynaClient.describeTable('TableName');
```

---

#smartQuery()#

Smart Query is the first smart function of DynaDoc. smartQuery is fairly versitile and capable of handling a lot of different situations. SmartQuery returns a raw DynamoDB response. The items you have found would be under 'Items' key and the total number found is under the key of 'Count'. 


Example Response:
```
{
   "Items": [{"ItemValue": 0}],
   "Count": 1,
   "ScannedCount": 1
}
```

Example Code:

```javascript
/**
 Function that automatically generates the necessary restful information for the
 Table in order to make requests to DynamoDB. This function makes it easier for
 developers to work with DynamoDB by giving them simple functions to query their
 tables. 

 DevNote: To use SmartQuery on a Primary Index you should pass in the
PrimaryIndexName to the method. IE. dynaClient.PrimaryIndexName //Is the name of the primary index.

 Requires: Smart functions to be enabled after the tableDescription or createTable() is filled out and called.

 @param indexName: (String) The index name (typically ending in '-index')
 @param hashValue: The value for the hash in whatever datatype the index hash is in.
 @param rangeValue: The range value for the index to compare or search for. (Required if Index Requires it)
 @param action: An action to take on the Range value. Examples: "<", "=", ">=", etc. (Optional, Default: '=')
 @param options (Object): Additional Options for query found in the AWS SDK. (Optional, Default: null)

 @returns promise: Result of the query to DynamoDB.
**/
//A full body request with everything in it.
var smartQueryResult = yield dynaClient.smartQuery(
    "GlobalSecondary-index", //IndexName
    "GlobalHash",            //PrimaryHash Value
    "GlobalRange",           //PrimaryRange Value
    "=",                     //Comparative action for the range value.
    12,                      //The max number of items to return.
    {                        //Additional options as defined by the AWS-SDK
       "ReturnConsumedCapacity": "TOTAL",
       "ScanIndexForward": false
    });

//Same query as above but without the additional params option.
smartQueryResult = yield dynaClient.smartQuery("GlobalSecondary-index","GlobalHash", "GlobalRange", "=", 12);

//A request that does not use a limit or define an action (limit is 10 by default, action is '=')
smartQueryResult = yield dynaClient.smartQuery("LocalSecondaryIndex-index","PrimaryHashTest", "SecondaryIndex");

/*
A request on the 'PrimaryIndex'. Use the PrimaryIndexName value attached to the dynaClient.
*/
smartQueryResult = yield dynaClient.smartQuery(dynaClient.PrimaryIndexName,"PrimaryHashTest", 1);

```

##smartBetween()##

Smart Between is an extension of smartQuery that allows indexes that support numeric Range values to use the BETWEEN
option. The BETWEEN option will query a range of two values. It is always inclusive (required from AWS-SDK).


Example Response:
```
{
   "Items": [{"ItemValue": 0}],
   "Count": 1,
   "ScannedCount": 1
}
```

Example Code:
```javascript
/**
 The smart query Between call. Will return items from the indexName that are
 between the given lowerRangeValue and the upperRangeValue.
 You can pass in an Integer to limit the number of items that are returned.

 @param indexName: (String) The index name (typically ending in '-index')
 @param hashValue: The value for the hash in whatever datatype the index hash is in.
 @param lowerRangeValue: The lower range value for the index to compare or search for. 
 @param upperRangeValue: The upper range value for the BETWEEN query.
 @param options (Object): Additional options for smartBetween.
        - Limit (Integer): Limit the number of documents to return (optional, Default = 10);
        - Other AWS Options like ScanIndexForward and ReturnConsumedCapacity, etc.
**/

//A BETWEEN call to pull Range values between 0 and 10 inclusively and limit results to 5 documents.
var smartBetweenResult = yield dynaClient.smartBetween("CustomerID-Date-index","Test1", 0, 10);

//The same call as above, but using the Primary Index for the current table.
smartBetweenResult = yield dynaClient.smartBetween(dynaClient.PrimaryIndexName,"Test1", 0, 10,{Limit: 5});
```

##smartBatchGet()##

SmartBatchGet allows for multiple documents to be returned form an array of objects containing hash and range values. This call does not require Describe Table, but instead relies on you to pass an array of TableNames that are used to map each additional arrays of hash and range value objects to get. 


Example Response:
```
{
   "Responses": {
       "TableName1": [{
           "ItemValue": 0
        }],
        "TableName2":[{
            "ItemValue": 32
        }]
    },
   "UnprocessedKeys":[<Contains Objects that were requested, but were not retrieved for some reason known to DynamoDB>]
}
```

Example Code:
```javascript
/**
Makes a request to DynamoDB to batchGet several items at one time. Takes an
array of TableNames and an object that is mapping TableName to an array of
object keys to retrieve from the database.

@params arrayOfTableNames (Array<String>): An array of table names that items
will be added to.
@params batchGetKeyObject (Object): An object that maps table names to arrays of
key objects that will be used to retrieve items from DynamoDB Table. This file
has the following structure:
{
    '<TableName>':[
        {'<HashKey>':'<HashValue>',
        '<RangeKey>':'<RangeValue>'}, (Repeating for each item to retrieve)
    ],(Repeating for Each Table)
}
**/

var smartBatchGetResult = yield dynaClient.smartBatchGet(['<TableName>'], 
{
 '<TableName>': [{
    '<PrimaryHash>':'<PrimaryHashValue>',
    '<PrimaryRange>':'<PrimaryRangeValue>'
  }]
});

```

##smartBatchWrite()##

SmartBatchWrite allows you to put and/or delete items from a table in batches. The function takes an array of Table names that are used to map arrays within the two other params to the tables. The 2nd parameter is an Object with keys of TableNames and values of arrays of objects containing the items you want to put into the table. The 3rd parameter is an object with keys of TableNames and values of an array of objects that contain the hash and range keys-value pairs to delete from the table. Both the 2nd and 3rd (Put and Delete Objects) are optional, but one must be provided or DynamoDB will throw a validation error.

BatchWrite will not return more unless DynaDoc settings for ReturnValues is set.
Example Response:
```
{
   "UnprocessedItems": [<Contains Objects that were requested, but were not retrieved for some reason known to DynamoDB>]
}
```

Example Code:
```javascript
/**
This function will create the smart payload given the following
params and send it to DynamoDB. This function supports both PutRequest and
DeleteRequest. You must pass seperate objects in as parameters for PutRequests
and DeleteRequest. Make sure that table names match the object keys.

@params arrayOfTableNames (Array): Array of the table names that will be
  affected.
@params putItemsObject (Object): An object whos Keys are tableNames and values
   are arrays of objects to put into each table.

   putItemsObject = {
   <TableName1>:[{<DocumentToPut},{<DocumentToPut},{<DocumentToPut}, etc...],
   <TableName2>:[{<DocumentToPut},{<DocumentToPut},{<DocumentToPut}, etc...],
}

@params deleteItemObject (Object): An object whos keys are TableNames and values
are arrays of key objects of documents that should be removed from that table.
The object structure is identical to putItemObject, but the items inside the
array should only have the Hash and Range key-values if applicable.

@param options (Object; Optional): The DynamoDB options for a batchWrite call.
    - ReturnValues: 'NONE' | 'ALL_OLD' | 'UPDATED_OLD' | 'ALL_NEW' | 'UPDATED_NEW'
    - ReturnConsumedCapacity: 'INDEXES | 'TOTAL' | 'NONE'
    - ReturnItemCollectionMetrics: 'SIZE' | 'NONE'
**/

var smartBatchWriteResult = yield dynaClient.smartBatchWrite(tableArray, putItemsObject, undefined, {"ReturnValues":"ALL_OLD"});

smartBatchWriteResult = dynaClient.smartBatchWrite(tableArray, putItemsObject, deleteItemsObject, {"ReturnConsumedCapacity":"TOTAL"});

//Some examples for the parameters and how they can be created.
var tableArray = [testData.TABLE_NAME1, testData.TABLE_NAME2];
var putItemsObject = {};
            putItemsObject[testData.TABLE_NAME1] = [{'PrimaryHash':'hansks928ks'},{'PrimaryHash':'2jjd92a3fa9'}];
            putItemsObject[testData.TABLE_NAME2] = [{'PrimaryHash':55, 'PrimaryRange':22}];
var deleteItemsObject = {};
deleteItemsObject[testData.TABLE_NAME2] = [{'PrimaryHash':98, 'PrimaryRange':32}];
//Now use the parameters to make the dynaClient call.
smartBatchWriteResult = dynaClient.smartBatchWrite(tableArray, putItemsObject, deleteItemsObject)
```

---

#DynaDoc Promise API#

DynaDoc has promisfied several of the AWS-SDK DocumentClient methods. They function identically to the AWS-SDK, but they now return promises (callbacks before).

##putItem()##

```javascript
/**
Promisfied Put Item API call.
The item must have the primary key (and Range key if applicable) already inside it
otherwise DyanmoDB will throw an error.

@param document (Object): The object add to the DynamoDB table (should include all necessary keys).

@param options (Object; Optional): The DynamoDB options for a putItem call.
    - ReturnValues: 'NONE' | 'ALL_OLD' | 'UPDATED_OLD' | 'ALL_NEW' | 'UPDATED_NEW'
    - ReturnConsumedCapacity: 'INDEXES | 'TOTAL' | 'NONE'
    - ReturnItemCollectionMetrics: 'SIZE' | 'NONE'
**/

//Put an item into the DynamoDB table. The result of the query is put into the putResult object.
var putResult = yield dynaClient.putItem({"PrimaryID":5423,"RangeID":23,"data":"MyData"}, {"ReturnValues":"ALL_OLD"});
```

##getItem()##

```javascript
/**
Get the item with Key value passed in.

@param Key: Should be an object, that represents the following structure.
{"PrimeKeyName":"MyHashKey"}
PrimeKeyName is the name of the primary key field in the DynamoDB table.
MyHashKey is the actual key to search the table for.
**/

//Put an item into the DynamoDB table. The result of the query is put into the putResult object.
var putResult = yield dynaClient.getItem({"PrimaryID":5423,"RangeID":23});
```


##query()##

```javascript
/**
Query call on a dynamoDB table. Query a index of some sort.
@param params: The completed call object for the DynamoDB Document Client Query API.
**/

//The params object is the necessary Query params from the AWS-SDK DynamoDB DocumentClient.
var queryResult = yield query(params);
```

##queryOne()##

```javascript
/**
Query call that only takes the three main arguments.
Simple assistant so the user does not have to make the payload for themselves.

 @param indexName: (String) The name of the Index that this query will search through.
 @param keyConditionExpression: (String)The Condition expression that is used to search through the index.
  Examples:
  "#hashKey = :hashkey and #rangeKey > :rangeKey"
  "#hashKey = :hashkey and #rangeKey = :rangeKey"
  "#hashKey = :hashkey"

 @param expressionAttributeValues: (Object) Key: Variable name in key Condition Expression, Value: The value of the variable.
 @param expressionAttributeNames: (Object) Key: Hash Variable name in the key Condition Expression, Value: The Name of the Hash attribute

This method is not intelligent and requires the user to provide each structure of the call.
use smartQuery() to use DynaDoc's intelligent system.
**/
//Example query for queryOne.
var queryOneResult = yield dynaClient.queryOne("SimpleIndex-index", "#tkey = :hkey", {":hkey":"2015-08-11T21:32:34.338Z"}, {"#tkey":"Timestamp"});
```

##deleteItem()##

```javascript
/**
Delete an item from the Table.
 @param key: (Object) Keyvalue for Primary Hash and Range Hash.

@param options (Object; Optional): The DynamoDB options for a deleteItem call.
    - ReturnValues: 'NONE' | 'ALL_OLD' | 'UPDATED_OLD' | 'ALL_NEW' | 'UPDATED_NEW'
    - ReturnConsumedCapacity: 'INDEXES | 'TOTAL' | 'NONE'
    - ReturnItemCollectionMetrics: 'SIZE' | 'NONE'
**/

//The item with PrimaryHash 5423 and Range of 23 will be removed from the table.
var itemRemoved = yield dynaClient.deleteItem({"PrimaryID":5423,"RangeID":23});
```

##updateItem()##

```javascript
/**
Update an item in the DynamoDB table.
@param params: (Object) Follow the
Example update params. This was taken directly from the AWS SDK DocumentClient Example.
All credit to AWS for the below example.
var params = {
  TableName: 'Table',
  Key: { HashKey : 'hashkey' },
  UpdateExpression: 'set #a = :x + :y',
  ConditionExpression: '#a < :MAX',
  ExpressionAttributeNames: {'#a' : 'Sum'},
  ExpressionAttributeValues: {
    ':x' : 20,
    ':y' : 45,
    ':MAX' : 100,
  }
};

**/

//params is the update object similar to the one above.
var result = yield dynaClient.updateItem(params);
```

##batchWrite()##

```javascript
/**
Promise based batchWrite call.
@param params (Object): The entire payload for batch write.
Please see the AWS SDK reference for batchWrite:
http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html#batchWrite-property

@param options (Object; Optional): DynamoDB options for a batchWrite() call.
    - ReturnValues: 'NONE' | 'ALL_OLD' | 'UPDATED_OLD' | 'ALL_NEW' | 'UPDATED_NEW'
    - ReturnConsumedCapacity: 'INDEXES | 'TOTAL' | 'NONE'
    - ReturnItemCollectionMetrics: 'SIZE' | 'NONE'

Note: You must provide table names in the params.
**/

//params is the update object similar to the one above.
var result = yield dynaClient.batchWrite(payload, {ReturnValues: 'ALL_NEW'});
```

##describeTable()##

This is an important method as it allows DynaDoc to be smart. DynaDoc will always parse the
result of this call and update its settings object. You can potentially change tables by calling this method
(It is recommended to create a separate dynaClient object for each table). This call should only be called
immediately after the dynaClient is created.

```javascript
/**
Function will make a call to get details about a table.

@param TableName : The Name of the DynamoDB table to query.
**/

//This returns the DynamoDB table description.
var tableDescription = dynaClient.describeTable('TableName');
```


##setSettings()##

Sets a few specific settings in the payload for DynamoDB. This method does not give you access to the payloads or the ability to dynamically add fields to the payload. The settings set here are the default items that are sent with every request.

```javascript
/**
Settings for the DynaDoc client to use.

This method does not change the TableName attribute.
In order to change the TableName you will need to either create a
new DynaDoc object or call describeTable with the new TableName.

This ensures that settings are not confused (would cause problems for
the smart query).

Options:
ReturnValues: 'NONE' | 'ALL_OLD' | 'UPDATED_OLD' | 'ALL_NEW' | 'UPDATED_NEW'
ReturnConsumedCapacity: 'INDEXES | 'TOTAL' | 'NONE'
ReturnItemCollectionMetrics: 'SIZE' | 'NONE'

@param userSettings: (Object) Specifies any setting that you want to set for every DynamoDB API call.
**/

//This will tell DynamoDB that you want all older return values from updates & puts.
dynaClient.setSettings({"ReturnValues":"ALL_OLD"});
```


## getTableName() ##

Simply returns the table name of this DynaClient.

```javascript
var tableName = dynaClient.getTableName();
```
---
Thanks and please let me know how I can improve this tool! Open issues to request new features and bugs you have found. Please provide as much detail with reproducible test cases. Thanks in advanced!

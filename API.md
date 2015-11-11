# DynaDoc API# 

Below is the list of javascript API for DynaDoc. The API will primarily use comments from the source. This will also include an example of how it can be used.

NOTE: DynaDoc API is not stable. There will be many changes and additions to the API over the next several weeks. It will not be considered stable until version 1.0.0 is released.

##Error Handling##

DynaDoc will throw errors that it encounters. If DynamoDB returns an error, it is throw from DynaDoc. If the AWS-SDK throws and error, it will be thrown up to you. DynaDoc currently does not catch nor suppress any errors. DynaDoc does not do any validation against passed in parameters (though I may implement this later). It will be your responsibility to make sure that the data passed to DynamoDB is valid.

---
##Constructor##

```javascript
/*
Constructor function. By creating a new one, you can simply
use the DynamoDB DocumentClient from the AWS SDK attatched as
dynaDocClient.dynamoDoc 
You can call describeTable at any time to update DynaDoc's 
description of the table.
@params AWS (Object):  The AWS SDK Client we are passed in the constructor.
@params tableName (String): The string name of the table to parse.

@returns dynaDocClient (Object): New Instance of DynaDoc.
*/
var dynaDocClient = new DynaDoc(AWS,TableName);
```

Constructors a new DynaDoc Client object. The Client Object has a reference to the DynamoDB DocumentClient as dynamoDoc.

---


##DynaDoc Smart Functions ##

Smart functions are the heart of DynaDoc. They generate the payload and everything that is necessary to make a query to DynamoDB. In order to use smart functions the describeTable() method must be finished first.

Before using smart functions please make the following call as soon as you create a DynaDocClient
```javascript
/**
 Describe a table to use smart Functions.
@params TableName (String): The name of the table for DynaDoc to use.
**/
dynaDocClient.describeTable('TableName');
```

---

#smartQuery()#

Smart Query is the first smart function of DynaDoc. smartQuery is fairly versitile and capable of handling a lot of different situations.

```javascript
/**
 Function that automatically generates the necessary restful information for the
 Table in order to make requests to DynamoDB. This function makes it easier for
 developers to work with DynamoDB by giving them simple functions to query their
 tables. 

 DevNote: To use SmartQuery on a Primary Index you should pass in the
PrimaryIndexName to the method. IE. dynaDocClient.PrimaryIndexName //Is the name of the primary index.

 Requires: Smart functions to be enabled after the tableDescription is filled out and called.

 @param indexName: (String) The index name (typically ending in '-index')
 @param hashValue: The value for the hash in whatever datatype the index hash is in.
 @param rangeValue: The range value for the index to compare or search for. (Required if Index Requires it)
 @param action: An action to take on the Range value. Examples: "<", "=", ">=", etc. (Optional, Default: '=')
 @param limit: An integer limit to the number of objects to return. (Optional, Default = 10)

 @returns promise: Result of the query to DynamoDB.
**/
//A full body request with everything in it.
var smartQueryResult = yield dynaDocClient.smartQuery("GlobalSecondary-index","GlobalHash", "GlobalRange", "=", 12);

//A request that does not use a limit or define an action (limit is 10 by default, action is '=')
smartQueryResult = yield dynaDocClient.smartQuery("LocalSecondaryIndex-index","PrimaryHashTest", "SecondaryIndex");

/*
A request on the 'PrimaryIndex'. Use the PrimaryIndexName value attached to the dynaDocClient.
*/
smartQueryResult = yield dynaDocClient.smartQuery(dynaDocClient.PrimaryIndexName,"PrimaryHashTest", 1);

```

##smartBetween()##

Smart Between is an extension of smartQuery that allows indexes that support numeric Range values to use the BETWEEN
option. The BETWEEN option will query a range of two values. It is always inclusive (required from AWS-SDK).

```javascript
/**
 The smart query Between call. Will return items from the indexName that are
 between the given lowerRangeValue and the upperRangeValue.
 You can pass in an Integer to limit the number of items that are returned.

 @param indexName: (String) The index name (typically ending in '-index')
 @param hashValue: The value for the hash in whatever datatype the index hash is in.
 @param lowerRangeValue: The lower range value for the index to compare or search for. 
 @param upperRangeValue: The upper range value for the BETWEEN query.
 @param limit (Integer): Limit the number of documents to return (optional, Default = 10);
**/

//A BETWEEN call to pull Range values between 0 and 10 inclusively and limit results to 5 documents.
var smartBetweenResult = yield dynaDocClient.smartBetween("CustomerID-Date-index","Test1", 0, 10, 5);

//The same call as above, but using the Primary Index for the current table.
smartBetweenResult = yield dynaDocClient.smartBetween(dynaDocClient.PrimaryIndexName,"Test1", 0, 10, 5);
```

---

Thanks and please let me know how I can improve this tool! Open issues to request new features and bugs you have found. Please provide as much detail with reproducible test cases. Thanks in advanced!

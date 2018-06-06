An interface for providing generic database connectivity functions.

## Properties

Property  | Description
:---------|:-----------
[Item(System.Int32)](Emmaliya.Database.IDatabaseQuery.Item(System.Int32)-Property)|Returns the value for the ordinal column in the current row of the SqlDataReader
[Item(System.String)](Emmaliya.Database.IDatabaseQuery.Item(System.String)-Property)|Returns the value for the named column in the current row of the SqlDataReader

## Methods

Method    | Description
:---------|:-----------
[CloseReader()](Emmaliya.Database.IDatabaseQuery.CloseReader()-Method)|Closes the current reader for this query, if it is open.
[ExecuteDataSet()](Emmaliya.Database.IDatabaseQuery.ExecuteDataSet()-Method)|Executes the query returning the results in a DataSet
[ExecuteJSON()](Emmaliya.Database.IDatabaseQuery.ExecuteJSON()-Method)|Executes the query returning a JSON string of the results
[ExecuteList``1()](Emmaliya.Database.IDatabaseQuery.ExecuteList``1()-Method)|Executes the query and returns the first column of the result set as a list of the given type X
[ExecuteNonQuery()](Emmaliya.Database.IDatabaseQuery.ExecuteNonQuery()-Method)|Executes a non-query SQL statement, returning the number of rows affected.
[ExecuteReader()](Emmaliya.Database.IDatabaseQuery.ExecuteReader()-Method)|Executes the query and initalizes the CurrentReader
[LatestId()](Emmaliya.Database.IDatabaseQuery.LatestId()-Method)|Returns the last identity value inserted by this query.
[Rollback()](Emmaliya.Database.IDatabaseQuery.Rollback()-Method)|Rolls back the current transaction, if there is one.

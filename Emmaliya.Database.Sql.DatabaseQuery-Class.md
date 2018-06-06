A powerful wrapper class for Sql Server database querying

## Properties

Property  | Description
:---------|:-----------
[IsPaged](Emmaliya.Database.Sql.DatabaseQuery.IsPaged-Property)|Determines whether or not the resultset will be paged.
[Item(System.Int32)](Emmaliya.Database.Sql.DatabaseQuery.Item(System.Int32)-Property)|Returns the value of the CurrentReader's row at the given column index.
[Item(System.String)](Emmaliya.Database.Sql.DatabaseQuery.Item(System.String)-Property)|Returns the value of the CurrentReader's row for the column identified by name.
[Sql](Emmaliya.Database.Sql.DatabaseQuery.Sql-Property)|The SQL statement that will be executed.
[TotalPages](Emmaliya.Database.Sql.DatabaseQuery.TotalPages-Property)|The total number of pages in this result set.
[TotalRecords](Emmaliya.Database.Sql.DatabaseQuery.TotalRecords-Property)|The total number of records returned as a result of executing the querying.

## Methods

Method    | Description
:---------|:-----------
[#ctor()](Emmaliya.Database.Sql.DatabaseQuery.#ctor()-Method)|Constructs a new instance of DatabaseQuery, using the ConnectionString
[AddParameter(System.String,System.Object)](Emmaliya.Database.Sql.DatabaseQuery.AddParameter(System.String,System.Object)-Method)|Adds the given name and value as parameter objects to this DatabaseQuery's parameter collection.
[AddParameter(System.Data.SqlClient.SqlParameter)](Emmaliya.Database.Sql.DatabaseQuery.AddParameter(System.Data.SqlClient.SqlParameter)-Method)|Adds the given SqlParameter to this DatabaseQuery's parameter collection.
[BeginTransaction()](Emmaliya.Database.Sql.DatabaseQuery.BeginTransaction()-Method)|Begins a transaction for this DatabaseQuery
[Close()](Emmaliya.Database.Sql.DatabaseQuery.Close()-Method)|Closes any open connection and data reader on this DatabaseQuery object
[CloseReader()](Emmaliya.Database.Sql.DatabaseQuery.CloseReader()-Method)|Closes the DataReader object associated with this DatabaseQuery
[Commit()](Emmaliya.Database.Sql.DatabaseQuery.Commit()-Method)|Commits the transaction started by BeginTransaction
[EnsureConnected()](Emmaliya.Database.Sql.DatabaseQuery.EnsureConnected()-Method)|Ensures that the SqlConnection object is connected to the client
[ExecuteDataSet()](Emmaliya.Database.Sql.DatabaseQuery.ExecuteDataSet()-Method)|Executes the query returning the results in a DataSet.
[ExecuteJSON()](Emmaliya.Database.Sql.DatabaseQuery.ExecuteJSON()-Method)|Executes the query returning a JSON string of the results
[ExecuteList``1()](Emmaliya.Database.Sql.DatabaseQuery.ExecuteList``1()-Method)|Executes the query and returns result set as a list of the given type X. If X is a ValueType, only the first column is returned, otherwise a new instance of X is created and its members are set to the columns with matching names.
[ExecuteNonQuery()](Emmaliya.Database.Sql.DatabaseQuery.ExecuteNonQuery()-Method)|Executes a non-query SQL statement, returning the number of rows affected.
[ExecuteReader()](Emmaliya.Database.Sql.DatabaseQuery.ExecuteReader()-Method)|Executes the query and initalizes the CurrentReader
[GetCommand()](Emmaliya.Database.Sql.DatabaseQuery.GetCommand()-Method)|Returns a command object initialized with all parameters and sql
[LatestId()](Emmaliya.Database.Sql.DatabaseQuery.LatestId()-Method)|Returns the value of @@IDENTITY
[Rollback()](Emmaliya.Database.Sql.DatabaseQuery.Rollback()-Method)|Rolls back the transaction


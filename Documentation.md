<title>Documentation</title>
<section class="panel p-1">
    <h3 class="panel-heading">Overview</h3>
    <div class="panel-body">
        <p>
            SqlMocks is unit testing framework designed to be used in conjunction with popular unit tesing frameworks. SqlMocks allows
            the user to mock a table, insert data into the mocked table, and run code, such as stored procedures, functions, etc.,
            against the mocked table(s). Additionally, once the tests are complete, roll-back the mocked tables to re-instate the tables
            in their original state.

            Initial development and testing was used in conjuction with NUnit unit testing framework.
        </p>
        <table class="table-bordered table-responsive-lg table-striped">
            <thead>
                <tr>
                    <td>Method</td>
                    <td>Description</td>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Mock(string cnString)</td>
                    <td>
                        Sets up the mocking environment by creating a database connection and transaction that is rolled
                        back once the test is complete.
                    </td>
                </tr>

            </tbody>

        </table>
    </div>
</section>
<section class="panel p-1">
    <h2 class="panel-heading">Initial Setup</h2>

    <content class="">
        <div class="panel-body">
            <p>
                Setting up unit tests using SqlMocks requires a database project to already be setup. For more information about setting up
                database projects or data-tier applications, please refer to Microsoft documtation found
                <a href="@dataTierLink">here.</a>
                <h4>Setup Steps:</h4>
                <ol>
                    <li>Create new project in the database project's solution.</li>
                    <li>Add NUnit NuGet package to the new test package (See Note Below).</li>
                    <li>Add SqlMocks NuGet pacakge to the new test package.</li>
                    <li>Add a new NUnit Test Class to the package.</li>
                </ol>

                At this point, you are ready start development on your unit tests!
                <br />
                Note: This should be compatible for use with any unit testing framework, NUnit is just the framework that has been used for testing development.
            </p>
        </div>
    </content>
</section>
<section class="panel p-1">
    <h2 class="panel-heading">Mocking Tables</h2>

    <content class="">
        <div class="panel-body">
            <h3>SqlMocks Methods Available for Mocking:</h3>
            <p>
                <h4>Setup:</h4>
                Call Mock(connectionString) – Initializes the database connection and setups up a database transaction to be used for the entire
                unit test. This will ensure that all changes can be rolled back and mocked tables can be restored to their prior state with all data
                still entact.
            </p>
            <h4>To Mock a Table/View:</h4>
            <p>
                Call MockObject(string schema, string objectName) – Within the transaction scope which was instantiated during setup, this will
                get the layout of the table, or view as a table, renames the current object, and creates the same schema as the original. Any
                constraints, triggers, or keys will be stripped from the table.
            </p>
        </div>
    </content>
</section>
<section class="panel p-1">
    
            <h2 class="panel-heading">Steps to Creating a fully functioning Unit Test</h2>
            <content class="">
                <div class="panel-body">
                    <p>
                        <ol>
                            <li>
                                Setup mock environment by calling Mock Method. This will wrap the test in a database transaction for roll-back after successful test
                                completion.
                            </li>
                            <li>
                                Mock all objects which the code under test has dependency on. This will ensure the code being tested is isolated.  This should include all tables, including reference tables to prevent constraint violations. See section on mocking objects here.
                                Assemble Expected Result Values.
                            </li>
                            <li>
                                Run code under test.
                                <br>
                                <code>
                                    Ex:<br>
                                    var queryExecProc = $"EXEC [stored procedure name here] '{param1}', '{param2}',…";<br>
                                    mock.ExecuteNonQuery(queryExecProc);<br>
                                </code>
                            </li>
                            <li>
                                Query for actual results on all mocked objects expected to be affected by code under test.
                                <br>
                                <code>
                                    Ex: <br>
                                    var actualResultQuery = $"SELECT column(s) FROM [mockTableSchema].[MockTableName] AS a where a.[someColumnName] = {param1}";<br>
                                    var actualResult = mock.ExecuteQueryToDatatable(actualResultQuery);<br>
                                </code>
                            </li>
                        </ol>

                    </p>
                </div>
            </content>
</section>
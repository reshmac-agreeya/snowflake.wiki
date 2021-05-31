### Prerequisite
You must have python 3.x version to make action with snowflake. if you are using older versions please update before you begin.

Update pip:
`python -m pip install --upgrade pip`

install required packages:
`pip install -r https://raw.githubusercontent.com/snowflakedb/snowflake-connector-python/v2.4.3/tested_requirements/requirements_36.reqs`

You have to install snowSQL CLI to access and make queries to the snowflake warehouse through CLI.

see here `https://docs.snowflake.com/en/user-guide/snowsql.html`

To connect snow snow flake with python you must have Snowflake Connector for Python that can be installed using the below command-

`pip install snowflake-connector-python`

### Import the Connector

`import snowflake.connector`

### Connect to Snowflake
`import snowflake.connector`

`ctx = snowflake.connector.connect(`
    `user='<user_name>',`
    `password='<password>',`
    `account='<account_name>',`
    `warehouse='<warehouse_name>',`
    `database='<database_name>',`
    `schema='<schema>', `
    `)`
`cs = ctx.cursor()`
`try:`
    `cs.execute("SELECT current_version()")`
    `one_row = cs.fetchone()`
    `print(one_row[0])`
`finally:`
    `cs.close()`
`ctx.close()`

here, account name you will find in your snowflake account url. till 1 (including 1) is the account name

`https://qr01393.ap-south-1.aws.snowflakecomputing.com/console#/monitoring/queries`

In the above example, account is - `qr01393.ap-south-1`

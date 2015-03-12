Shoryuken::Later does not attempt to create any DynamoDB tables for you.

To create a schedule table you can use the [aws-sdk-ruby](https://github.com/aws/aws-sdk-ruby) gem:

#### Using AWS SDK v1

```ruby
# create a table (25 read and 25 write capacity units)
ddb = AWS::DynamoDB.new
ddb.tables.create('shoryuken_later', 25, 25, hash_key: {id: :string})
```
[(SDK v1) TableCollection#create documentation](http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/DynamoDB/TableCollection.html#create-instance_method).


#### Using AWS SDK v2

```ruby
# create a table (25 read and 25 write capacity units)
ddb = Aws::DynamoDB::Client.new
ddb.create_table(table_name: 'fubar',
                 attribute_definitions: [{attribute_name: 'id', attribute_type: 'S'}],
                 key_schema: [ {attribute_name: 'id', key_type: 'HASH'} ],
                 provisioned_throughput: { read_capacity_units: 25, write_capacity_units: 25 })
```
[(SDK v2) DynamoDB#create_table documentation](http://docs.aws.amazon.com/sdkforruby/api/Aws/DynamoDB/Client.html#create_table-instance_method).
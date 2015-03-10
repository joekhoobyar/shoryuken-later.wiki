Shoryuken::Later does not attempt to create any DynamoDB tables for you.

To create a schedule table you can use the [aws-sdk-ruby](https://github.com/aws/aws-sdk-ruby) gem:

```ruby
# create a table (25 read and 25 write capacity units)
ddb = AWS::DynamoDB.new  # or Shoryuken::Later::Client.ddb
ddb.tables.create('shoryuken_later', 25, 25, hash_key: {id: :string})
```
[TableCollection#create documentation](http://docs.aws.amazon.com/AWSRubySDK/latest/AWS/DynamoDB/TableCollection.html#create-instance_method).
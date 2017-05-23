## Create
Creates a new Test Case.

Full hash
```ruby
TODO: add the hash
```
### Example
```ruby
client = TMJ::Client.new
client.TestCase.create({ "projectKey": 'JQA', 
                         "name": 'Ensure the axial-flow pump is enabled' })
```

## Update

### Example
```ruby
client = TMJ::Client.new
client.TestCase.update('JQA-T1234', {"name": "Ensure the axial-flow pump is enabled"})
```

## Delete

### Example
```ruby
client = TMJ::Client.new
client.TestCase.delete('JQA-T1234')
```

## Find

### Example
```ruby
client = TMJ::Client.new
client.TestCase.find('JQA-T1234')
```

## Search

### Example
```ruby
client = TMJ::Client.new
client.TestCase.find('projectKey = "JQA"')
```

## Add Attachment - TODO

## Create New Test Result
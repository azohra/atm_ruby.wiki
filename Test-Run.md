## Create
Create a new test run.
Full hash
```ruby
TODO: add hash
```
#### Example
```ruby
client = TMJ::Client.new
client.TestRun.create({"name": "Full regression",
                      "projectKey": "JQA"})
```
## Find
#### Example
```ruby
client = TMJ::Client.new
client.TestRun.find('JQA-R123')
```
## Delete
#### Example
```ruby
client = TMJ::Client.new
client.TestRun.delete('JQA-R123')
```
## Search
#### Example
```ruby
client = TMJ::Client.new
client.TestRun.search('projectKey = "JQA"')
```
## Create New Test Run Result
#### Example
```ruby
TODO: 
```
## Update Last Test Run Result
#### Example
```ruby
TODO:
```

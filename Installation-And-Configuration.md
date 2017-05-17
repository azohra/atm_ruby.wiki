## Installation

Add this line to your application's Gemfile:

```ruby
gem 'tmj_ruby'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install tmj_ruby

#### Configuration

Setup configuration in your setup file if you need to configure it once
```ruby
TMJ.configure do |c|
  c.base_url    = 'http://localhost'
  c.auth_type   = :basic
  c.project_id  = 'PD'
  c.test_run_id = 'TR-I123'
  c.environment = 'Mobile'
  c.username    = 'Test'
  c.password    = 'test'
end
```

Or do it everytime you create a client
```ruby
client = TMJ::Client.new(base_url: 'http://localhost', auth_type: :basic, 
                         project_id: 'PD', test_run_id: 'TR-I123', 
                         environment: 'Mobile', username: 'Test', password: 'test')
```
Service is a class with collection of methods. It can be useful when using internal services.

### How does it work?
Often we need use some counters. It can be any limits, counters of views and so much more. Let's try to create service for it.

Run `rails g service counter`
It will create new file: 'app/services/counter_service.rb'. 

Redis is good place to store counters. Let's define our client for service:

```ruby
# app/services/counter_service.rb
class CounterService < Methodist::Service
  client Redis.new(host: "localhost", port: 6380, db: 15) # Pass redis instance here
  # Other code here.
end
```

Next we should define methods what can be necessary for our counters. We need _increment_ our counter, we need _fetch_ current value, and we need _clear_ counter. 

Let's define methods:

```ruby
# app/services/counter_service.rb
class CounterService < Methodist::Service
  client Redis.new(host: "localhost", port: 6380, db: 15) # Pass redis instance here
  
  attr_reader :counter_name

  def initialize(counter_name)
    @counter_name = counter_name
  end
  
  def increment
    current_value = fetch(counter_name)
    new_value = current_value + 1
    client.set(counter_name, new_value)
  end

  def fetch
    client.get(counter_name) || 0
  end

  def clear
    client.del(counter_name)
  end
end
```

Now we can use our service to count page views:
```ruby
page_view_counter = CounterService.new(:page_view)
page_view_counter.increment
page_view_counter.fetch #> 1
page_view_counter.increment
page_view_counter.fetch #> 2
page_view_counter.clear
page_view_counter.fetch #> 0
```


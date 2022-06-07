# Running the server
From the root of the project, execute `bin/bunny_server`, in less than a second the server should be running.

# TweetWeatherConsumer
This consumer listen in `sample.in` wich binds in `weather.out`, so everything published in `weather.out` will call this consumer, the required data is in json format and the required parameter are `city` and `state`, for example:

```json
{
  "city": "Cascavel",
  "state": "Paraná"
}
```

### What does this consumer do?
- Fetch weather information from `openweathermap.org` api based on city and state params
- Format the response to a tweet
- Tweets the message

# Rpc::CurrencyConsumer
This consumer listen on `rpc.currency` and has no bindings, so to publish to this queue you need to publish on default queue using `rpc.currency` as routing_key, you can (and should) use [Rpc Client](#Rpc-Client) to perform this action, since the Rpc Client will have a queue for the response.

Params are in json format, you should send `amount`, wich the default is `1.0`, `from` wich default is `USD` and `to` wich default is `BRL`, like the example:

```json
{
  "amount": 10.0,
  "from": "BRL",
  "to": "USD"
}
```

This consumer will fetch the current currency from [Api Layer](https://apilayer.com) and reply to the queue defined in `reply_to` property.

# Rpc client
`Class Mq::Rpc`

This is the client for RPC communication, this will send a message to the specified queue, and wait for a response, like a request-response pattern, but much faster. You can send any kind of string as parameter, even a json in string format.

### Usage example:
```ruby
currency = Mq::Rpc.new('rpc.currency').call({ amount: 5.0, from: 'USD', to: 'BRL' }.to_json)
puts currency
```

The output from the code should be something like `24,50`, wich is the current value when you convert 5 dolars in Brazilian reais.

# Publisher

`Mq::Publisher` is the class where you insert your codes to publish into exchanges, for example, there is `tweet_weather` class method wich accepts `city` and `state` as params, and it will publish the params as json into `weather.out` exchange, for example:

```ruby
Mq::Publisher.tweet_weather('Cascavel', 'Paraná')
```

If the server is running, the consumer `TweetWeatherConsumer` will receive this message and will tweet the current weather for that city.

Any other publishes should be written in this class as class methods.
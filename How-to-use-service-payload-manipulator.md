The `service-payload-manipulator` gem provides a way to manupulate responces from web services. It works like a stab.

### Available methods

This gem can:
*  Replace values

```ruby
manipulator.modify_getWSCustomerReputationRiskInfoOutParmsResponse({
  :namespace => 'http://services/',
  :values => {
	:errorCODE => 'changed'
  }
})
```

*  Empty values

```ruby
manipulator.modify_getWSCustomerReputationRiskInfoOutParmsResponse({
  :namespace => 'http://services/',
  :remove => [ 'return' ]
})
```

*  Add elements

```ruby
manipulator.modify_servicename({
  :namespace => 'http://services/',
  :add => [
	{
  	  :node => 'return',
	  :content => '<to_add><content>something</content></to_add>' 
	}
  ]
})
```

*  Remove elements

```ruby
manipulator.modify_getWSCustomerReputationRiskInfoOutParmsResponse({
  :namespace => 'http://services/',
  :empty => [ 'return' ]
})
```

### Start

Before you start working with this gem, you need to install `evil-proxy` and set your application to work with it.
Then you need to add this to your `env.rb` file:

```ruby
  require 'evil-proxy'
  require 'evil-proxy/async'
  require 'service_payload_manipulator'

  $service_payload_manipulator = ServicePayloadManipulator.new
  $proxy = EvilProxy::HTTPProxyServer.new Port: 8080
  $proxy.before_response do |req, res|
	res.body = $service_payload_manipulator.manipulate_body(res.body)
	res.content_length = res.body.length
  end
  $proxy.start

  Before do
	$service_payload_manipulator.clear_instructions
  end

  at_exit do
	$proxy.shutdown
  end
```

### Usage

You call a service and have a responce like that:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
<soapenv:Body>
  <ns2:servicename xmlns:ns2="http://namespace/">
    <return>
      <message>Client found</message>
    </return>
  </ns2:servicename>
</soapenv:Body>
</soapenv:Envelope>
```

Let's take a look at how you would use one of these methods in your cucumber scripts:

```ruby
   Given(/^The customer does NOT exist$/) do
	$service_payload_manipulator.modify_sevicename({
		:namespace => 'http://namespace/',
		:empty => [ 'customers' ]
	})
   end
```

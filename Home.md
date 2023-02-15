# General notes:

We use [amqp-connection-manager](https://www.npmjs.com/package/amqp-connection-manager) with documentation available under [github link](https://github.com/jwalton/node-amqp-connection-manager)

## Implementation notes:
**Server interface**
`registerRoute (Qname, route-key, exchange-name )`

**Client interface**
`sendRequest('exchange-name', route-key, rpc=true, callbackFn)`



## Vision:
[miro board](https://miro.com/app/board/uXjVPpIeJN0=/)

![Screenshot 2023-02-15 at 19 24 11](https://user-images.githubusercontent.com/6040157/219119025-9b9102e1-5074-4037-8421-ff2745187a75.png)

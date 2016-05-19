Welcome to the kurbi-chat-prototype wiki!

There are 2 apps and 3 server endpoints:

## APPS

**Provider Configuration App (single page)**

**Demo App**

## ENDPOINTS

**Load chat box into a provider's web page**

* URL: _GET_ http://kurbi.stamplay.com/????????
* HOST: Stamplay CodeBlock

**Receive the customization form, compile to Stamplay, return snippet**

* URL: _POST_ http://chat.gokurbi.com/chatbox/
* HOST: server 'chat1' on DigitalOcean
* [Docs](https://github.com/KurbiHealth/kurbi-chat-prototype/wiki/Customization-Form-Endpoint)

**Initiate chat conversation through SocketIO (COMING)**

* URL: _POST_ http://chat.gokurbi.com/chat
* HOST: server 'chat1' on DigitalOcean
Before starting, make sure you accomplish the following requisites:

- Your compiled flash file ( **.swf* ) is served via *http://* protocol and not by *file://*. This means that, if you're debugging your flash file from your browser by double click it, it won't allow you to use sockets; Flash security policies won't allow a local (*file://* protocol) file to access the internet. To test your swf in a browser, you'll have to upload it on an http server and test it.

## Problem

Flash clients work a little bit different than native applications; some permissions and configurations must be set before managing this kind of clients. The first big requirement is a setting a [flash policy file server](http://www.adobe.com/devnet/flashplayer/articles/socket_policy_files.html); it's basically an http server which is usually mounted on port 843 and respond to request with an xml file with some security directives. By default, this behaviour is not covered by haxe, openfl nor this library.

## Solution

There are multiple ways to solve this:

### A) Do nothing

If you're developing a local application, you may not need to do anything at all. Try your client in flash target, and see if it works with your current configuration.

### B) Let `extension-networking` handle it

TODO: ...

## C) Setup a policy file server

You may want to setup a policy file server according to [this article](http://www.adobe.com/devnet/flashplayer/articles/socket_policy_files.html). After setting and running your flash policy server, change your client's code, adding the `policy_file_url` parameter:

````hx
var client = Network.registerSession(NetworkMode.CLIENT, {
  ip: server_ip,
  port: 8888,
  policy_file_url: 'http://your.domain.com/crossdomain.xml'
});
````


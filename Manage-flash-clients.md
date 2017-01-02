## Problem

Flash clients work a little bit different than native applications; some permissions and configurations must be set before managing this kind of clients.

The first big requirement is a setting a [flash policy file server](http://www.adobe.com/devnet/flashplayer/articles/socket_policy_files.html); it's basically an http server which is usually mounted on port 843 and respond to request with an xml file with some security directives. By default, this behaviour is not covered by haxe, openfl nor this library.

Before starting, make sure you accomplish the following requisites:

- Your compiled flash file ( **.swf* ) is served via *http://* protocol and not by *file://*; Flash security policies won't allow a local (*file://* protocol) file to access the internet. To test your swf in a browser, you'll have to upload it on an http server and test it.
  - Some tools (like `FlashDevelop`) do serve these files with `http` when running within the IDE.
- Policy files' urls are unique per application; your client must connect to a single server, handling only one session at a time.


## Solution

There are multiple ways to solve this:

### A) Do nothing

If you're developing a local application, you may not need to do anything at all. Try your client in flash target, and see if it works with your current configuration.

### B) Let `extension-networking` handle it

We've created a [small server](..../tree/master/src/networking/sessions/server/FlashPolicyServer.hx) to manage policy files servings. This is the HTTP response for all requests from that server:

````xml
HTTP/1.1 200 OK
Content-Type: text/xml

<cross-domain-policy>
  <site-control permitted-cross-domain-policies="master-only"/>
  <allow-access-from domain="*" to-ports="*" />
</cross-domain-policy>
````


To add flash support to your server, just use the `flash_policy_file_port` parameter on the server side of your application to allow flash clients to connect:

````hx
var server = Network.registerSession(NetworkMode.SERVER, {
  ip: '0.0.0.0',
  port: 8888,
  max_connections: 4,
  flash_policy_file_port: 9696 // Different than `port`!
});
server.start();
````

Now, you've to change your client's code to download that policy file from the server:

````hx
var client = Network.registerSession(NetworkMode.CLIENT, {
  ip: server_ip,
  port: 8888,
  // The `/crossdomain.xml` is important! Don't omit it!
  flash_policy_file_url: 'http://127.0.0.1:9696/crossdomain.xml'
});
client.start();
````

## C) Setup a policy file server

If you want to have full access to policy files, you may want to setup a policy file server according to [this article](http://www.adobe.com/devnet/flashplayer/articles/socket_policy_files.html) instead of using our server. After setting and running your flash policy server, change your client's code, adding the `flash_policy_file_url` parameter:

````hx
var client = Network.registerSession(NetworkMode.CLIENT, {
  ip: server_ip,
  port: 8888,
  flash_policy_file_url: 'http://server_ip:port/crossdomain.xml'
});
client.start();
````

Make sure that your policy file is accessible!

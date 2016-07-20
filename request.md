line
----

Line has three parts: method, path and http/version number.

method
~~~~~~

- get

The get method requests a representation of the specified resource. Requests using get should only retrieve data and should have no other effect.

- head

The head method asks for a response identical to that of a get request, but without the response body. This is useful for retrieving meta-information written in response headers, without having to transport the entire content.

- post

The post method requests that the server accept the entity enclosed in the request as a new subordinate of the web resource identified by the uri.

- put

The put method requests that the enclosed entity be stored under the supplied uri.

- delete

The delete method deletes the specified resource.

- trace

The trace method echoes the received request so that a client can see what (if any) changes or additions have been made by intermediate servers.

- options

The options method returns the http methods that the server supports for the specified url. This can be used to check the functionality of a web server by requesting '*' instead of a specific resource.

- connect

The connect method converts the request connection to a transparent tcp/ip tunnel, usually to facilitate ssl-encrypted communication (https) through an unencrypted http proxy.

- patch

The patch method applies partial modifications to a resource.

path
~~~~

http/version number
~~~~~~~~~~~~~~~~~~~
- http/1.1

- http/2

header
------

body
----

reference
---------

- `Hypertext Transfer Protocol <https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol>`_.

- `List of HTTP header fields <https://en.wikipedia.org/wiki/List_of_HTTP_header_fields>`_.

## Chapter 1. Overview of HTTP
### Web Clients and Servers
Web content lives on web servers.Web servers speak the HTTP protocol, so they are often called HTTP servers. These HTTP servers store the Internet’s data and provide the data when it is requested by HTTP clients. The clients send HTTP requests to servers, and servers return the requested data in HTTP responses.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:1565925092/files/httpatomoreillycomsourceoreillyimages96826.png)

The most common client is a web browser, such as Microsoft Internet Explorer or Netscape Navigator. The server tries to find the desired object (in this case, “/index.html”) and, if successful, sends the object to the client in an HTTP response, along with the type of the object, the length of the object, and other information.

### Resources
Web servers host web resources . A web resource is the source of web content. The simplest kind of web resource is a static file on the web server’s filesystem. These files can contain anything: they might be text files, HTML files, Microsoft Word files, Adobe Acrobat files, JPEG image files, AVI movie files, or any other format you can think of.
![Architecture](http://matteofigus.github.io/presentations/oc-jsconfuy/img/oc.png)

OpenComponents' heart is a REST API. It is used for consuming and publishing components.

### Consuming rendered components

This is the easiest way to consume components. Useful for server-side requests performed by applications that are not able to execute Javascript (for instance, Java or C# apps). The result will be html.

When doing browser-rendering with old browsers such as IE8, this modality will be useful too. Despite this modality is functional, it is not optimal. The amount of information that travels over the HTTP request is very verbose and poorly cacheable.

### Consuming unrendered components

This is the most optimal way to consume components. This is used by the node.js OC client and the browser client as default modality. The response contains mostly 3 parts:
- the data used to render the component (the view-model)
- the components' compiled view's url (the jade/handlebars view is compiled to a javascript closure during the publish process and uploaded to the CDN)
- information about the component (version, view type, etc)

Both the browser and the node.js client, after making this request, are going to perform the rendering.
A simplified representation may look like this:

```js
var data = { ... };
var compiledView = function(data){ ... };
var html = compiledView(data);
```

The benefit of this approach derives from components' immutability: despite data can change for every request we make to the component, the view is immutable and infinitely cacheable. This means that both the node.js client and the browser, after a request to a component, will keep a cache of the compiled view and keep the responses small and tidy.

### What happens when a publish is made

When publishing a component, the CLI will perform the following operations:
- First the component is analysed to make a preliminary validation and then compiled by uglifying the server-side logic (the `server.js` file), precompiling the view to javascript, and then uglifying the compiled view. If anything is wrong with the code, more than likely it will be detected during this phase and publish will be aborted. There are extra operations such as bundling the `json` resources linked to the `server.js` and applying some safety checks to prevent infinite loops and things like that.
- Then the `package.json` is reworked in such way that contains information about the bundling and the newly created files.
- A bundle is produced and a tar.gz file is created
- The CLI contacts the registry and makes a PUT request for component with given version
- The CLI now waits a response from the registry, and gets back either the components' unique endpoint or shows an error message

When the Registry API receives a PUT request for the component, it will perform the following operations:
- First the registry verifies a component with the same name and version doesn't already exist. If it does, it immediately refuses to proceed
- If the registry implements an authorisation mechanism (at the moment it is optional and customisable) it will verify the credentials
- The package will be uncompressed and saved to a temporary location
- If the registry implements a validation phase for the components' `package.json`, it will be done now. This is optional and customisable
- Then, the registry will upload the resources to S3 following the path `baseDir/componentName/version/files`.
- The compiled view, called `template.js` will be uploaded, together with `package.json` and all the static resources, with no restrictions in terms of public visibility. This is because both are needed by the clients in order to perform the rendering.
- The `server.js` will be uploaded with some restrictions in terms of public visibility. This is because the code may contain private information and secrets that shouldn't be shared publicly. Only the registry instances (which contain S3 credentials) will be able to access this file.
- In the S3 bucket, a `components.json` will be updated for containing the components' name and version. This will be needed to allow other registry instances to know about the newly published component
- The API responds successfully

### How distribution works

When a registry instance is running, a polling mechanism will look for changes done to the `components.json` file in the S3 bucket. As soon as a change will be detected (because a publish happened) - the instance will know about that. In this way we can have many registry instances, differently geo-located, consuming the same s3 bucket: in fact, after the first data fetch from S3, everything will be kept in memory.

This comes handy in case of network issues between the registry and S3: when the polling mechanism will fail, the registry will keep retrying, in the meanwhile it will be totally able to serve components until the connection is re-established. The worst it can happen, if a new publish happened during the network issues, some consumer may be able to get the new versions and some not. The following scenario describes a possible use-case:
- Component is present in the registry with version `1.2.3`.
- Component is published for version `1.2.4` by registry instance `x`.
- Network problems start to happen and registry instance `y` fails to sync with S3
- Consumers for version `1.2.4` accessing the registry instances via a load balancer, will get the component when instance is `x`, and a `404` error when happen to consume instance `y`.
- Consumers for version `1.X.X` accessing instance `x` will get the component for version `1.2.4` and when happen to be in instance `y` they get `1.2.3`.

A couple of considerations here: 
- Consuming strict versions is never recommended
- Polling time is usually something that happens every 5 seconds. This means that in case of network issues, most likely all the instances will be having problems (and the publish will fail in the first place) or all of them will know about the component quick enough
- The registry publishes a set of events in case of errors. This allows maintainers to setup monitoring and alerting on top of it.
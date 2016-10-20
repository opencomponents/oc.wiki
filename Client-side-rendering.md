To make this happen, your components registry has to be publicly available.
This is all you need:
```html
<html>
  <head></head>
  <body>
    <oc-component href="http://my-components-registry.mydomain.com/hello-world/1.X.X"></oc-component>
    <script src="http://my-components-registry.mydomain.com/oc-client/client.js"></script>
  </body>
</html>
```

For more information about client-side operations, look at [this page](Browser-client).
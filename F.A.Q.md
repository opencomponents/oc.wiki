### What's the difference between rendered and un-rendered components?

Un-rendered components delegate the rendering to the clients. This is useful for performance and cacheability.
[More details about rendered components](Architecture-overview#consuming-rendered-components) and about [un-rendered components](Architecture-overview#consuming-un-rendered-components)

### What happens when a publish is made?

[Look at this page](Architecture-overview#what-happens-when-a-publish-is-made)

### How the distribution works?

[Look at this page](Architecture-overview#how-distribution-works)

### Can I link a CDN on top of the S3 bucket?

Yes! Either you use Cloudfront or any other vendor's on top of the S3, you will get a url, for instance `https://123456789.cloudfront.org/...` or `https://my-cdn.my-company.com`. Then set the `s3.path` property in the [registry configuration](Registry#registry-configuration).

### Can I avoid using S3?

There is no support for other vendors at the moment. But if you feel like you would get some value on integrating other vendors or investigating other approaches, let us know, we would be happy to discuss that, especially if you would be able to contribute with some Pull Requests. Just open an issue first and join the conversation!

If you are limited by your business from using third-party SaaS solutions, consider looking into [minio](https://minio.io), an open-source self-hosted S3-compliant storage API.

### I already use S3 to save my assets via a consolidated build pipeline. Can I reference this files from my OC components?

Yes. OC allows you to bundle all the resources a component needs inside itself (and takes care of putting all the stuff in place during the publishing), but you are free to link (absolutely) any other static asset inside your components' markup. OC will still need S3 for saving its stuff though: if you decide to share the same S3 bucket (probably because you already got a configured CDN on top of it) be careful! In particular, 
- OC heavily relies on S3 for its operations. Dedicating its own bucket is a good measure for limiting it to interfere with any other application.
- OC saves some files with different ACL policies when a component is published. If your bucket is already configured to be completely public (it may be the case if you use it for hosting a static site), this may not be good for OC as you may not want to expose some private stuff. In this case, you may need to get a separate bucket so that you can apply the appropriate configuration.
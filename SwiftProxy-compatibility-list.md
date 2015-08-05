This page lists applications known to have compatibility with SwiftProxy and any configuration needed to use them.  Usually one must explicitly set the endpoint and use TempAuth.

### [Apache jclouds](https://jclouds.apache.org/)

```java
Properties properties = new Properties();
properties.setProperty("jclouds.keystone.credential-type", "tempAuthCredentials");
BlobStoreContext context = ContextBuilder
        .newBuilder("openstack-swift")
        .credentials(identity, credential)
        .endpoint("http://127.0.0.1:8081/auth/v1.0")
        .overrides(properties)
        .buildView(BlobStoreContext.class);
```

### Swift client

```
swift -A http://127.0.0.1:8081/auth/v1.0 -U local-identity -K remote-identity list
```
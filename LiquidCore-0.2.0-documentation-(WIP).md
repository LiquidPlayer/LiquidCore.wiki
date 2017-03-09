The LiquidCore Project
----------------------

LiquidCore provides an environment for developers to create native mobile micro apps that can in turn be embedded into _other_ apps.  Think: native `<iframe>` for mobile apps.  A LiquidCore micro app is simply a [Node.js] module that can be served from the cloud, and therefore, like in a webpage, it can be modified server-side and instantly updated on all mobile devices.

LiquidCore is currently only available on Android, but will be ported to iOS.

## The Micro Service

A *micro app* is built on a *micro service*.  A micro service is nothing more than an independent Node instance whose startup code is referenced by a URI.  For example:

```java
MicroService service = new MicroService(androidContext, new URI("http://my.server.com/path/to/code.js"));
service.start();
```

The service URI can either refer to a server URL or a local Android resource (e.g. `android.resource://com.example.myapp/raw/some_js_file`, where `some_js_file.js` resides in `res/raw/some_js_file.js` -- note that the `.js` is omitted from the URI when using an Android resource).  LiquidCore is designed to primarily use remote URLs, as dynamic updates are an important value proposition, but local resources are supported for both debugging and/or backup (e.g. as a factory preset if the network is not available).

A micro service can communicate with the host app once the Node.js environment is set up.  This can be determined by adding a `ServiceStartListener` in the `MicroService` constructor:

```java
MicroService service = new MicroService(androidContext, new URI("http://my.server.com/path/to/code.js"),
    new MicroService.StartServiceListener() {
        @Override
        public void onStart(MicroService service) {
            // .. The environment is live, but the startup JS code (from the URI)
            // has not been executed yet.
        }
    }
);
service.start();
```

A micro service communicates with the host through a simple [`EventEmitter`](https://nodejs.org/api/events.html#events_class_eventemitter) interface, eponymously called `LiquidCore`.  For example, in your JavaScript startup code (code.js in this example):

```javascript
LiquidCore.emit('my_event', {foo: "hello, world", bar: 5, l337 : ['a', 'b'] })
```

On the Java side, the host app can listen for events:

```java
// ... in the StartServiceListener.onStart() method:

service.on("my_event", new MicroService.EventListener() {
    @Override
    public void onEvent(MicroService service, String event, JSONObject payload) {
        try {
            android.util.Log.i("Event:" + event, payload.getString("foo"));
            // logs: I/Event:my_event: hello, world
        } catch (JSONException e) {
            e.printStackTrace();
        }
    }
});
```

Similarly, the micro service can listen for events from the host:

```java
JSONObject payload = new JSONObject();
payload.put("hallo", "die Weld");
service.emit("host_event", payload);
```

Then, in Javascript:

```javascript
LiquidCore.on('host_event', function(msg) {
   console.log('Hallo, ' + msg.hallo)
})
```

### Virtual File System

A micro service **namespace** is uniquely referenced by its URI _path_ (excluding the filename).  In the example above, its namespace would be `http://my.server.com/path/to`.  This allows multiple instances of a micro service, or even different micro services (with different filenames in the same path) to share data between them.  In web terms, this acts like the cookie space to ensure that micro services from different providers remain isolated from each other.

Some definitions:

**Host**: The hosting app -- that is, the native Android app that includes the LiquidCore library.

**Micro service:** A Node.js module whose code is referenced by a URI

**Instance:** A single instance of a micro service.  Each instance operates in its own thread and in its own Node.js environment.  Two instances of the same micro service are independent of each other, except that they share a virtual file system.

**Namespace:** A namespace, specified by the _path_ of the micro service URI, identifies which micro services share a virtual file system.  Namespaces are not hierarchical.  For example, `http://foo.org/a` and `http://foo.org/a/b` are two completely different namespaces; one does not inherit from another.

Each namespace its own virtual file system, but can share files between instances running in the same namespace on the same host (via `/home/local` or `/home/cache`), or make them publicly available (via `/home/public`).  The directory structure is as follows:

```
home
  |
  +--- node_modules
  |
  +--- module
  |
  +--- temp
  |
  +--- cache
  |
  +--- local
  |
  +--- public
         |
         +--- data
         |
         +--- media
                |
                +--- Pictures
                |
                +--- Movies
                |
                +--- Ringtones
                |
                +--- ...
```

#### /home

Read-only directory which acts only as a holding bin for other directories

#### /home/node_modules

Read-only directory containing included node modules.  These modules can be loaded using `require()`.  These modules are in addition to the standard built-in Node.js modules.  As of version 0.2.0, only `sqlite3` is natively included.

#### /home/module

Read-only directory.  Contains downloaded javascript code for the micro service.  As these files change on the server, they will be updated and cached here.

#### /home/temp

Read/write directory.  This directory is private to a single instance of a micro service.  The contents of this directory live only as long as the underlying Node.js process is active. This directory is appropriate only for very short-lived temporary files.

#### /home/cache

Read/write directory.  This directory is available to all micro service instances running in the same namespace on the same local host.  The host is the host app which uses an instance of the LiquidCore library.  Files in this directory will be deleted on an as-needed basis as they age and/or a memory space quota is breaching.

#### /home/local

Read/write directory.  This directory is the persistent storage for a namespace and is shared amongst all instances running in the same namespace _and_ on the same local host.  All content in this directory will persist so long as a micro service in this namespace is installed on the host.  This directory will only be cleared when all micro services in the namespace are "uninstalled".  Uninstallation happens for micro services that have not been used in a long time and when space is required for installing new micro services.

#### /home/public

Read-only directory which acts as a holding bin for other public directories.  This directory may not exist if no external (SD card) storage is available.

#### /home/public/data

Read/write directory for namespace-specific data.  This directory is shared between all instances of a micro service namespace on all hosts (local or not).  Its contents are publicly available for any app to access, though its true location on external media is somewhat obscured.  This directory persists so long as a namespace micro service is still installed on any host.  If all micro services in a given namespace are uninstalled from every host, this directory will also be cleared.

#### /home/public/media

Read-only holding directory for public media-specific directories.

#### /home/public/media/[MediaType]

Read or read/write directory (depending on permissions given by the host) for known media types.  These types include Pictures, Movies, Ringtones, Music, Downloads, etc. as exposed by Android and typically reside at a true location like `/sdcard/Pictures`, for example.  Files in these directories are never cleared by LiquidCore, but can be managed by any other app or service.

Everything else will result in an `ENOACES` (access denied) error.


[Node.js]:https://nodejs.org/


```
$ mkdir ~/fhircast
$ cd ~/fhircast
$ git clone https://github.com/fhircast/sandbox.git
Cloning into 'sandbox'...
remote: Counting objects: 404, done.
remote: Compressing objects: 100% (237/237), done.
Receiving objects:  83% (336/404), 404.00 KiB | 388.00remote: Total 404 (delta 209), reused 317 (delta 130), pack-reused 0
Receiving objects: 100% (404/404), 555.59 KiB | 378.00 KiB/s, done.
Resolving deltas: 100% (209/209), done.
```

```
$ cd sandbox/FhircastSandbox
$ dotnet run
Using launch settings from ~\fhircast\sandbox\FHIRCastSandbox\Properties\launchSettings.json...
Hosting environment: Development
Content root path: ~\fhircast\sandbox\FHIRCastSandbox
Now listening on: http://localhost:5000
Application started. Press Ctrl+C to shut down.
```

The FHIRcast sandbox management console is now running at [http://localhost:5000/client](http://localhost:5000/client).

Now, let's work on a client to create a subscription.

Next Step: (2. Run a client](https://github.com/fhircast/sandbox/wiki/2.-Run-a-client)
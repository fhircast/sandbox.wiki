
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

$ cd sandbox/FhircastSandbox
$ dotnet run
Using launch settings from ~\fhircast\sandbox\FHIRCastSandbox\Properties\launchSettings.json...
Hosting environment: Development
Content root path: ~\fhircast\sandbox\FHIRCastSandbox
Now listening on: http://localhost:5000
Application started. Press Ctrl+C to shut down.
```


dotnet run
You can then start issuing HTTP requests to the server. Here's an example using curl that will go through a request-notify workflow:

events='switch-patient-chart'
event='switch-patient-chart'
topic='some_topic'
# Make a subscription towards the hub.
curl http://localhost:5000/api/hub -d "hub.callback=http://localhost:5000/api/echo&hub.mode=subscribe&hub.topic=${topic}&hub.events=${events}&hub.secret=very-secret" \
  `# Since the subscription is validated asynchronously, we wait for one second.` \
  && sleep 1 \
  `# List the subscriptions of the hub.` \
  && curl http://localhost:5000/api/hub \
  `# Notify the hub that something happened using the non-standard client API of` \
  `# the sandbox web client. This will be converted by the hub to a FHIRcast` \
  `# notification and sent to all subscribers that match the topic/event.` \
  && curl -i -d "{ \"topic\": \"${topic}\", \"event\": \"${event}\", \"patientIdentifier\": \"abc123\" }" http://localhost
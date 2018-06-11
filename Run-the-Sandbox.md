n order to run the webserver locally, run:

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
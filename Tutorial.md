FHIRcast is a specification that enables the synchronization of healthcare applications in real time in order to show the same clinical content to a common user. See more at http://fhircast.org/.

This tutorial will help walk you synchronizing your app with an EHR using the downloadable FHIRcast sandbox. 

After completing this tutorial, you should be able to:

* Understand how your app is launched from an EHR using the SMART on FHIR 
* Subscribe to a practitioner’s session.
* Receive notification of a change to the user’s session.
* Cancel your subscription. 

## Overview
As part of this tutorial, you will subscribe to user's session, receive notifications when events occur in that session's workflow and finally unsubsribe from the session.

You will download and run the [FHIRcast sandbox](https://github.com/fhircast/sandbox). The sandbox acts as a mock EHR. It simulates a user's workflow events (such as opening a patient's chart). Simularly, this [simple python gist](http://bit.ly/fhircast-py) can be used as a FHIRcast subscriber.

### Setup
* The [sandbox](https://github.com/fhircast/sandbox) is a .Net Core application. First, install the [.NET Core SDK](http://dot.net/).
* The [provided FHIRcast client](http://bit.ly/fhircast-py) is a standalone python3 client. Install python3. 

Next Step: [Run the sandbox](https://github.com/fhircast/sandbox/wiki/Tutorial/Run the Sandbox)

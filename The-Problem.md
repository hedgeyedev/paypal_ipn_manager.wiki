# Overview

This page talks about why this project is needed.  It has to do with the interaction
between **PayPal** and **our application** when PayPal transmits **IPN** notifications.

# The PayPal Interaction With Our Business Application

When **PayPal** events occur, **PayPal** notifies our business application by sending an IPN
containing information about the event.  The protocol is:

1.  **PayPal** sends **IPN** to our application via an HTTP request.
1.  Our application responds to the request with an HTTP 200 response.
1.  To confirm that the IPN isn't fake, our application transmits back a version of what **PayPal** sent.
1.  **PayPal** scans our **IPN** "echo" to see if it represents the information it transmitted to us.
1.  **PayPal** then sends an acknowledgement that validates or invalidates our handshake.

# So What's The Problem?

**PayPal** frequently batches all of the recurring payment IPNs for income from our monthly charges for our various products across our customers.  Between steps **3** and **5** above, **PayPal** sometimes goes into a mode where quite a few seconds are required for it to process our acknowledgement.  So received IPN records start bottlenecking one of our web engines, and, under periods of heavy use, can really slow the web server down.

Here's a sequence diagram of what's going on:

![Original Sequence Diagram](https://raw.githubusercontent.com/hedgeyedev/paypal_ipn_manager/master/wiki/sequence_diagram_original.svg)

# Links

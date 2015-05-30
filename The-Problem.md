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

**PayPal** frequently batches all of the recurring payment IPNs for income from our monthly charges for our various
products across our customers.  Between steps **3** and **5** above, **PayPal** sometimes goes into a mode where quite
a few seconds are required for it to process our acknowledgement.  So received IPN records start bottlenecking one of
our web engines, and, under periods of heavy use, can really slow the web server down.

Here's a sequence diagram of what's going on for one IPN:

[[images/sequence_diagram_original.jpg]]

So, if the following conditions are met, then other business needs for this server will really be slowed down:

1.  Lots of IPN requests incoming from **PayPal**.
1.  Each acknowledge request back to **PayPal** takes a long time for **PayPal** to complete.
1.  Limited throughput capacity on our app.

# Possible solutions:

## Add More Capacity

This is a legacy Rails 2 app that's been creaking along.  Too much work.

## Add a box to simply handle the acknowledgement cycles back to PayPal

Indeed, that's the solution.

### Simply Use Sinatra?

So why don't we simply generate a Sinatra app to do this; after all
if we simply read each IPN that **PayPal** sends us, then process the acknowledge cycle and send it to our app
before we accept another one from PayPal, then that could work.

But...

What's to keep PayPal from making simultaneous requests?

### A Parallel Architecture is Attractive

With an Elixir capability, how PayPal sends IPNs to us is moot.   One process can quickly dispatch the
incoming PayPal requests into parallel processes, each one taking as much time as it needs.

Moreover, just because **PayPal** slams us with requests doens't mean we "return in kind."  Indeed,
each of our IPN processes can patiently (and synchronously) request the acknowledge hand-shake with
**PayPal** via a single server process.  When the server process finishes, the IPN process can then
notify our app with the verified information and then that IPN process is done.
 
Or, if we want to avoid any situation where **PayPal** might inadvertently dump "a ton" of IPNs on us,
we can set up a pool to keep from being overrun. #paranoid

So, here's what we can accomplish:

[[images/sequence_diagram_enhanced.jpg]]

# Links

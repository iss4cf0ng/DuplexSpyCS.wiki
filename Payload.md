# Abstract
Various types of backdoor payloads are available.

# Basic Payload
## Merged
The "Merged" payload is the most basic type. It includes the full functionality of the DuplexSpy remote control.
Simply run the Merged payload to activate all features immediately.

# Implant Payload
The "Implant" payload is designed for stealthy deployment.
All Implant payloads must be invoked remotely; you must first generate a Merged payload to trigger them.
## Small
While the Merged payload is convenient, one of its drawbacks is the high volume of network traffic it generates.
This is due to periodic screenshot captures and constant ping tests.
In contrast, the "Small" payload establishes an encrypted socket channel first but does not take screenshots or perform ping tests until explicitly invoked by the DuplexSpy controller.

## Tipoff
Sometimes, you may want to remotely control a host without having the payload store your server’s address.
The "Tipoff" payload is designed to handle such cases.

In essence, Tipoff listens for specific types of incoming packets (SYN, UDP, ICMP, or HTTP).
The DuplexSpy controller can craft a special packet and send it to the host running the Tipoff payload.
The payload will then extract critical information from the packet headers—such as the source IP (DuplexSpy server IP), source port (DuplexSpy server listening port), and password.
It hashes the password using SHA-256 and compares it against the pre-stored hash embedded during payload generation.
If the hashes match, it will establish a secure, encrypted socket connection to the server.
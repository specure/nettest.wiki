# Server network
* **Deploy cloud-based server network** (More precise automatic client measurements. Just use the client without any parameters)
* **Server self-registration** (Anyone can setup and run their own server which can become part of the official cloud network)

# Additional parameters
* **Jitter and packet loss measurements** (Keeping the previous functionality while making the feature more robust - no separate QOS server needed)
* **Ping, jitter and packet loss under full load** (In addition to the ping, jitter and packet loss in an idle state)

# CLI Improvements
* **Measurement units improved** (Default kbps, Mbps or Gbps depending on the measured speed. A switch added to change the default behavior)
* **CLI client showing progress** (A new default mode where the client is outputing intermediate results as well, using the /r character)
* **Improved table formatting in CLI** (Fixing unnecessary gaps)
* **Adding server info to CLI** (Details on the server, its IP address and name, included in the CLI output header)
* **Raw output in CLI** (Removing any unnecessary text and the table, easier for parsing)

# Windows client
* **Fixing the upload on slow networks**
* **Moving the config file from /etc/nettest.conf** (to some standard destination)
* **Existing GUI client to use nettest 2.0** (instead of the node-based engine)
* **Create an installable package** (and add this to the Microsoft Store)

# Signal Tracker
* **Modify the signal tracker to use nettest 2.0** (instead of iPerf 3)
* **Add functionality for continuous measurements and limiting the bandwidth**

# Flutter Client
* **Modify the client to use nettest 2.0** (instead of the legacy engine)

# MacOS Client
* **Modify the client to use nettest 2.0** (instead of the node-based engine)**

# Linux Client
* **Modify the client to use nettest 2.0** (instead of the node-based engine)**
* **Create a .deb package**
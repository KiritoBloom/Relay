# Relay

Real-time client-server messaging system. CSEN 503, Introduction to Communication Networks, Winter 2026.

## Team

- Mohamed Ahmed (mohamed.elsaadi@student.guc.edu.eg)
- Ziad Elaskary (ziad.elaskary@student.guc.edu.eg)
- Adham Gharib (adham.gharib@student.guc.edu.eg)
- Khaled Ali (khaled.ali@student.guc.edu.eg)
- Tutorial TA: Abdulrahman Fahmy

## Overview

- One laptop runs the server, each team member's phone runs the client.
- Server and clients connect over the same local Wi-Fi network.
- The client is a mobile-friendly web interface, no app install needed.
- Messages travel in real time between all connected clients.
- The server stores messages so history survives reconnects and restarts.

## Architecture

- Server: Python, FastAPI, WebSockets for live messaging, REST for history and login, SQLite for storage.
- Client: mobile-friendly web page, plain HTML, CSS and JavaScript, works in the phone browser.
- Transport: TCP, with one WebSocket connection per client for the whole session.
- Storage: SQLite on the server laptop, one table for users, one for messages, one for groups.
- Deployment: server runs on one laptop on the local Wi-Fi, clients open the server address in their browsers.

## Application-layer protocols

Two protocols, as the project requires at least two.

- Protocol 1, Relay Chat Protocol (custom, JSON over WebSocket): live messages, presence, acknowledgements. Each message is a JSON object with type, sender, room, text, timestamp and a unique message id.
- Protocol 2, Relay REST API (HTTP): user registration, login, fetching message history, listing rooms and users. Plain JSON request and response.
- Comparison: WebSocket gives push delivery with low latency, REST gives simple request and response for history and setup. The design document reports measured latency for both.

## Additional features

Two features, as the project requires two.

- User registration and persistent storage: accounts with usernames, messages stored in SQLite, full history retrievable on any device after reconnect.
- Group chat: rooms with multiple members, messages in a room reach every member, room list and member list in the client.

## Transport and reliability

- Simultaneous multiple client connections, one WebSocket per client.
- Bi-directional message exchange between all connected clients.
- Instant synchronization on reconnect: on reconnect the client asks for messages since its last seen id, the server sends the missing ones, no manual refresh.
- No message loss: the server stores every message before forwarding it, and the client acknowledges receipt.
- No message duplication: every message carries a unique id, the client and server both ignore ids they already saw.
- Graceful handling of closed sockets: a client disconnect removes only that connection, other clients keep working, the server logs the disconnect.

## Server metrics

- Number of active connections, updated live.
- Messages sent and received per second.
- Average message latency, measured end to end.
- A simple metrics page on the server for monitoring and debugging during the demo.

## Performance evaluation

Three metrics, each measured and reported with a comparison.

- Latency: average time for a message to travel from sender to recipient, measured for the WebSocket protocol and for REST.
- Protocol comparison: latency and throughput of the custom WebSocket protocol versus the REST API.
- Scalability: latency and delivery success with 2, 4 and 8 simultaneous clients.
- Additional comparison: group chat versus direct messages, or near versus far from the Wi-Fi access point, depending on what the tests show.

## Work split

Four equal parts, one per member. Each part is code-heavy, so every member has a similar amount of code in the repo. The work that is not code (performance evaluation, design document, demo) is shared, not loaded onto one person: each member measures their own part, writes their own section of the document, and presents their own part in the demo. The shared contract between parts is the message format and the REST endpoints, defined in the protocols section above.

- Mohamed Ahmed, server core and transport: WebSocket server, connection management, message routing, offline queue and instant sync on reconnect, no loss and no duplication, graceful handling of closed sockets. Also: server performance tests and the server section of the design document.
- Ziad Elaskary, client and interface: mobile-friendly web client, responsive layout, distinct chat logs per user, live rendering without refresh, client-side reconnect, message input and display, online users list. Also: client performance tests and the client section of the design document.
- Adham Gharib, protocols and persistence: the two application-layer protocols and message encapsulation, user registration, SQLite storage, message history retrieval. Also: protocol comparison measurements and the protocols section of the design document.
- Khaled Ali, group chat and server metrics: group chat rooms and membership, server real-time metrics and statistics, metrics page. Also: metrics validation and the features section of the design document.

Shared by all four: performance evaluation (each member measures their own part), design document (each member writes their own section), live demo (each member presents their own part), code review of each other's work.

## Repository structure

- server: the FastAPI server, WebSocket handling, REST endpoints, storage.
- client: the mobile-friendly web interface.
- docs: the design document PDF and supporting material.

## Setup

- Implementation is in progress. Run instructions will be added here as each part lands.
- Planned setup: start the server on the laptop, note the laptop IP on the local Wi-Fi, open that address in each phone browser, register or log in, start messaging.

## Demo

- Live demo: four phones connected to the server laptop on the same Wi-Fi, sending and receiving in real time, within 5 minutes.
- Oral defense: each member answers questions on their own part and on the shared design.

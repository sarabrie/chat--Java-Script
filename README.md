# Async Chat Simulation

A browser simulation of a client-server chat, written in plain JavaScript. Three clients (Tiferet, Sara and Miriam) exchange messages through a simulated server, and each step lights up on screen.

## How it works
1. A `Client` wraps a message in a `Package`.
2. Its `Cable` queues the package and passes it to the `Server`.
3. The `Server` processes its own queue one package at a time.
4. The receiving client's cable delivers the message.

Delays simulate network and server time. The project demonstrates `async`/`await`, Promises, queues and JavaScript classes.

## Tech stack
JavaScript · HTML · CSS (no frameworks)

## Running
Open `html/main.html` in a browser on Windows. Some file references differ in letter case from the files, so a case-sensitive host will not find them.

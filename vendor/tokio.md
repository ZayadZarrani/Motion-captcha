# vendor/tokio

Async runtime for the API server. Runs many connections on a few threads. The
blocking pool from tokio is used for challenge rendering so CPU work never stalls
network work. Enable the multi-thread runtime, timers, signals and networking.

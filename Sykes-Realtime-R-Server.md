# Notes on Sykes Realtime R server

## Summary

I was able to install R on an Azure Ubuntu linux server and run our sample chat data through it to gauge its performance.  Using a 4x server with 7G memory I was able to achieve a throughput of 50 evaluations a second using 6 worker processes.  A single evaluation takes 1/10 the second or less.


## Goals  

* Create an R Server that we can use to run the "R" sentiment analysis in real-time in place of more expensive options.

* Load the system to see if we can scale it up to handle the Sykes chat stream.


## results



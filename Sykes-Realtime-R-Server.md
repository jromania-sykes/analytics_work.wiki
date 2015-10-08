## Summary

I was able to install R on an Azure Ubuntu linux server and run our sample chat data through it to gauge its performance.  Using a 4x server with 7G memory I was able to achieve a throughput of 50 evaluations a second using 6 worker processes.  A single evaluation takes 1/10 the second or less.

## Details

* RServe is a extension of R that allows a Rserve client talk to an R instance over the network.
* Using a RServe, client you can set up a R environment, load libraries and Data sets and then execute R scripts in series to avoid repeatedly paying the price of setup.  I was able to load the sentiment analysis and dictionary and then call the 'sentiment' function on each chat message when it arrived.
* RServe scales by creating a new instance for each new connection (or worker).  By adding connections we can process a stream of text messages in parallel.

## Next Steps?

* Integrate R server sentiment into First Call.
* Evaluate/Tune/Compare sentiment results to Microsoft results.
* Determine the latency requirements and bandwidth of a corporate-wide system.


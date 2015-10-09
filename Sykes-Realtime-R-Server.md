## Summary

I was able to create a real-time 'R' processor/server on an Azure Ubuntu Linux VM and run our sample chat data through it to gauge its performance.  Using a 4x server with 7G memory I was able to achieve a throughput of 30 evaluations a second using 4 worker processes.  A single evaluation takes 1/10 the second or less.  

## Details

* RServe is a extension of R that allows a Rserve client code to programmatically execute R code and get result  over the network.
* Using a RServe client you can set up a R environment, load libraries and Data sets and then execute R scripts in series to avoid repeatedly paying the price of setup.  I was able to load the sentiment analysis and dictionary and then call the 'sentiment' function on each chat message when it arrived.
* RServe scales by creating a new instance for each new connection (or worker).  By adding connections we can process a stream of text messages in parallel.
* I analyzed arrival rates in our database and only found two adjacent minutes that were greater than 1/2 transaction second (this system handled 30/sec).  I suspect some system event caused these spikes to 6 times the normal highest traffic rate.  Even so, this spike would consume less than 1/10 bandwidth of the server under test.

## Next Steps?

* Integrate R server sentiment into First Call.
* Evaluate/Tune/Compare sentiment results to Microsoft results. Is R solution equivalent quality?
* Model the latency and bandwidth requirements of a corporate-wide system.
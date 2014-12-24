Nana is a design by contract library for C/C++ orginally released as GNU Nana (but under the BSD license :-)).
(code upload in progress, once its stable again I'll announce it which should be shortly).

Nana provides improved support for assertion checking and logging in GNU C
and C++. It provides:

	o Operations can be implemented directly in C or by generating 
	  debugger commands which do the checking and logging only if the 
	  application is run under the debugger. The debugger based calls
	  require are very space efficient (0 or 1 bytes per call). 
	o Support for assertion (invariant checking) including:
		+ Space and time efficient (at least versus <assert.h>)
		  For example: assert(i>=0) uses 53 bytes on a i386 vs 
		  an optimised nana call which uses 10 bytes per call.
		+ Checking can be turned on or off at compile or run time.
		+ The action taken when an error is detected can be modified 
		  on a global and per/call basis.
	o Support for logging (printf style debugging) including:
		+ Logging can be turned on and off at compile or run time.
		+ Logging to files, processes or circular buffers in memory
		  with optional time stamping.
	o Support for the quantifiers of predicate calculus (forall, exists).
	o Measurement of space/time overheads for code fragments (see perf/)
	o A shortform/HTML code overview generator (see shortform/).
          [A shortform consists of the function headers together with
	   their pre/post conditions]

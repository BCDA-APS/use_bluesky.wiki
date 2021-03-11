# FAQ: Bluesky Frequently-Asked Questions for the APS

**Q1**: What is the relationship between Bluesky and PyEpics? Is PyEpics underneath Bluesky? And do we need full blown Bluesky or can I just use PyEpics?

**A1**:  The best entrypoint at the moment is probably the Bluesky [on-line tutorial](https://blueskyproject.io/bluesky/tutorial.html). There is not an FAQ, but it's a good note.  <font color="blue">This FAQ page was started in response to this question.</font>

* The *Bluesky* Framework has component packages.

  * The *bluesky* package coordinates data collection methods.

  * The *ophyd* package describes how the hardware is interfaced (read, 
control, ...).  For EPICS, ophyd uses PyEpics (or caproto which APS is 
not planning to use) to communicate with every PV.

  * The *databroker* package receives data from "bluesky" and stores it. 
APS is using the mongodb backend to store most data, with area detector 
and other such large data stored in files on disk.

In principle, you can use direct PyEpics to control EPICS.  PyEpics 
provides all you *need*, but not all you probably *want*.

Via the interface chain from IOC:ChannelAccess:PyEpics:ophyd:bluesky, 
the bluesky RunEngine provides a standard set of tools for managing the 
data acquisition workflow.  (In PyEpics, you would have to implement 
these tools for yourself.  Your choices would optimize certain features 
and probably complicate or eliminate other useful features the bluesky 
RunEngine provides.)  
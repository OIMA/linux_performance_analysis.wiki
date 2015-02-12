**Why we should test the performance?**

While you are developing a GNU/Linux Kernel specially when you are modifying drivers code or *.config* file settings, you are changing the Operating System behavior.

Performance isn't something that you can start testing at the end of your development cycle. You need to start testing the behavior of your system in a continuous way.

**Goals** *(not limitative list)*

* To create an continous performance analysis framework for GNU / Linux distributions
* Should be created using Open Source code
* Should be public (preferably)
* The framework should be fully automated (builds, tools setup and launch, execution, reporting and bug tracking).
* It should execute the most common open source performance tools:

    * Lmbench
    * Fio
    * Unixbench
    * IOzone
    * IOping
    * LatencyTOP
    * Power Top -> this is focused more on power, but it will be included as part of this framework
    *Others to be defined*

**Why we have to use the "most common performance tools" ?**

LMbench: Is a test focused on memory (read / write / cache), latencies, and CPU clock rate, covering such areas.
Fio: Is a test focused on Input Output with several other interesting stuff
Unixbench: TBD
IOzone: Similar to Fio, but is focused on disk performance.
IOping: As his name indicate
LatencyTOP: Shows the latencies of different system components, very important to debug and root cause.

**More stuff to be defined**




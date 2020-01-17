Welcome to the Application-Process-Monitoring wiki!

Monitoring application performance is done for many reasons including, but not
limited to:
– Detecting systemic problems with software,
such as memory leaks
– Determining if computing resources are
sufficient for the mix of software being used
(number of CPUs, network bandwidth,
memory, disk space, disk speed)
– Detecting malicious activity in a system

The APM tool will monitor the application
performance by collecting metrics at
both:
– Process level
– System-level

Linux provides the ability to collect performance metrics at the process level for both CPU and memory
• Using ps, you can see the %CPU and %memory that any process is using
• If the applications are utilizing most of or all of the CPU, you may consider adding cores to a VM or processors to a physical machine
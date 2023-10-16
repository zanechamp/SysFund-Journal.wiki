In this lab, we used several analyitic tools:
  iotop
  iostat
  ioping
  sysbench

iotop is analyzes the input output speed and latency of the system disk by user. This allows us to determine which user is impacting run speed.
iostat is similar to iotop, except it analyzes run speed by device. This allows us to determine hardware idle time, which when running a server is time money wasted. This could also potentially help troubleshoot partition/disk issues.
ioping pings the disk and records the latency time. This is very similar to regular ping, except you're measuring the disk's time to process a command, as opposed to measuring a network's latency/connectivity.
sysbench is similar to ioping, except it measures latency in the memory instead of the disk. This would help us identify the specific hardware causing issue in the event of a problem. It also would allow us to determine if a specific piece of software is too strenuous on our memory.
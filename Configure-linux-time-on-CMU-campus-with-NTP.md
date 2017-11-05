Default ntp traffic to external servers is blocked on campus. One needs to connect to schools' ntp server to sync time if needed. [Here](https://www.cs.cmu.edu/~help/networking/ntp.html) is a list of ntp servers SCS offers. 

    ```
    sudo ntpdate NEW-PARSLEY.SRV.CS.CMU.EDU
    ```

One probably wants to add these servers to /etc/ntp.conf as well.
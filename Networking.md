# About TCP buffer

- bandwidth delay product

https://en.wikipedia.org/wiki/Bandwidth-delay_product

- RHEL setting for TCP receive and send buffer size

sysctl net.ipv4.tcp_rmem  # Receive buffer sizes

sysctl net.ipv4.tcp_wmem  # Send buffer sizes


![image](https://github.com/user-attachments/assets/0f905e64-ca8d-4e9a-a83c-aee7d4f23435)

- RHEL statistic for TCP send window

ss -i

netstat -tn

![image](https://github.com/user-attachments/assets/bc620b01-160a-4965-b6b3-d65bfccbf207)


# How They Interact:

The TCP send buffer contains data waiting to be sent. TCP sends data from this buffer, but it must respect the size of the TCP send window, which controls how much unacknowledged data can be "in flight" to the receiver.
The size of the send buffer might be larger than the send window. In such cases, not all data in the buffer will be sent immediately. TCP will send chunks of data, waiting for acknowledgments before sending more, depending on the current size of the send window.

Example:
If you have a TCP send buffer of 16MB, but the send window is only 1MB, TCP can only send 1MB of unacknowledged data at a time. The remaining 15MB will stay in the send buffer until TCP can send more (i.e., as the send window opens up based on acknowledgments from the receiver).

In summary, the send buffer is a storage mechanism for data waiting to be sent, while the send window governs how much data can be sent and unacknowledged at any moment, based on network and receiver conditions.


While you cannot directly set the TCP send window to a specific value, you can adjust various parameters that influence the send window, such as the send buffer size, congestion control algorithm, window scaling, and advertised window settings. By tuning these, you can influence how much data is allowed to be sent based on network conditions and receiver capabilities.


# Conclusion
- not setting any buffer setting in application and let TCP stack dynamically adjust
- application buffer size is lower than BDP then reducing max throughput it can achieve
- when TCP send buffer is larger than BDP, resulting application write to TCP socket but not send immediately
- dynamically adjusting content base at the point of write to TCP socket may not be beneficial. Example as market data conflation/skipping for a slow consumer






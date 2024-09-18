About TCP buffer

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



Conclusion
- not setting any buffer setting in application and let TCP stack dynamically adjust
- application buffer size is lower than BDP then reducing max throughput it can achieve
- when TCP send buffer is larger than BDP, resulting application write to TCP socket but not send immediately
- dynamically adjusting content base at the point of write to TCP socket may not be beneficial. Example as market data conflation/skipping for a slow consumer




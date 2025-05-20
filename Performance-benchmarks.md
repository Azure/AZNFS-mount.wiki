# Setup
[Test parameters: Standard D96ds v5, File size: 100GB, Linux NFS is with nconnect =16, Linux kernel 5.x.x ; Test used: DD test]

# Read Throughput
<html>
<body>
<!--StartFragment-->
No. of files | AZNFS (Throughput Gbps) | NFS Linux (Throughput Gbps) | AZNFS (CPU usage) | Linux-NFS (CPU usage)
-- | -- | -- | -- | --
1 | 27.01 | 4.73 | 7 | 2
2 | 53.10 | 9.50 | 15 | 4
4 | 85.23 | 19.50 | 28 | 6
8 | 86.83 | 34.22 | 35 | 11
16 | 86.53 | 51.05 | 36 | 17
32 | 86.70 | 66.04 | 36 | 21
64 | 86.82 | 69.88 | 35 | 26

<!--EndFragment-->
</body>
</html>




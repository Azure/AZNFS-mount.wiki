**Welcome to the AZNFS (3.0) wiki!**

For customers requiring NFS 3.0 protocol support or POSIX compliance, Azure Blob Storage natively supports NFSv3 (aka BlobNFS). It enables Azure Blob storage access for customers’ legacy applications without requiring changes. BlobNFS is accessed via the Linux NFS client combined with our [AZNFS](https://github.com/Azure/AZNFS-mount) mount helper package, which streamlines mounting and reliably connecting to Blob Storage’s NFS endpoints. Please note that BlobNFS only supports access over a virtual network since Azure Entra ID based auth isn’t yet available on NFS 3.0.  

Today, we’re excited to announce an update to [AZNFS](https://github.com/Azure/AZNFS-mount/wiki/Instructions-to-install-and-use-latest-version-of-AZNFS) (3.0) for BlobNFS, which now uses the same libfuse3 library that powers BlobFuse bringing significant improvements in performance and scale. The updated AZNFS (3.0) for BlobNFS delivers significantly higher throughput, larger file support, better metadata performance, and removes user group limits, enhancing performance for demanding workloads.

 * Maximize Virtual Machine throughput: AZNFS now supports up to 256 TCP connections (up from16 in native NFS) allowing throughput to reach VM NIC bandwidth (the maximum data transfer rate of virtual machine’s network interface card) or storage account limits. This benefits HPC workloads by ensuring high throughput for large dataset operations. Additionally, a small number (4 or fewer) of parallel file reads/writes can now fully saturate the VM NIC bandwidth even for larger VM sizes.
 * Enhanced read/write speed: The updated AZNFS client outperforms native NFS client for read and write scenarios. For example, single file read/write performance is improved by a factor of 5x and 3x respectively, which can be useful for large database backup tasks requiring high single file throughput for writing and reading backup files. Refer to the [link](https://github.com/Azure/AZNFS-mount/wiki/Performance-benchmarks) for a detailed performance comparison.
 * Removal of the user's group limit: Linux NFS clients with a local Identity server can pass access permissions for up to 16 groups of a user, restricting resource access for users belonging to more than 16 groups. This update allows FUSE to handle permission checks, removing the 16-group limitation.
 * Improved metadata query performance: READDIR can query more directory entries in one call. The Linux client has a limit of 1MB, whereas the updated AZNFS can now reach up to 3 MB. Customers with numerous files will experience quicker listing and metadata operations with reduced latency. This will be beneficial for workloads like EDA (Electronic Design Automation) and HPC (High Performance Computing) which often involve reading metadata for considerable number of files before selecting a subset for processing.
 * Support for large file sizes (up to 5TB): The new release can support larger file sizes for sequential write patterns. Due to larger block sizes possible with AZNFS, users can create larger files up to the 5TB limit. With Linux clients, under best conditions, the max. file sizes were limited to ~3TB. CAD tools producing simulation and checkpoint data files over 3TB will benefit from this improvement.

The following charts compare performance between updated AZNFS (3.0) and the Native Linux client. Please refer the [detailed benchmarks](https://github.com/Azure/AZNFS-mount/wiki/Performance-benchmarks) for more details.
[Test parameters - VM: Standard D96ds v5, File size: 100GB, Linux NFS is with nconnect =16, Linux kernel 5.x.x ; Test used: DD test]
Note: The VM supports higher read throughput than write throughput. For updated AZNFS, throughput starting from 4 parallel file read/write operations is constrained by VM NIC bandwidth, or it can scale higher.

<img width="752" height="415" alt="image" src="https://github.com/user-attachments/assets/9e1b7637-847c-49bb-8877-ab819a66ff60" />
<img width="752" height="415" alt="image" src="https://github.com/user-attachments/assets/614715d8-8e41-4d8b-8e90-71d3809b56e2" />


**Getting Started**

Please register for the preview using this [form](https://forms.microsoft.com/r/MGBrprn6hz).

Please refer the [link for instructions](https://github.com/Azure/AZNFS-mount/wiki/Instructions-to-install-and-use-latest-version-of-AZNFS) on how to install and use latest version of AZNFS. 
For any queries or feedback, please contact us at aznfs@microsoft.com.

**References:**

[Network File System (NFS) 3.0 protocol support for Azure Blob Storage](https://learn.microsoft.com/azure/storage/blobs/network-file-system-protocol-support-how-to)

[Mount Blob Storage by using the Network File System (NFS) 3.0 protocol on Linux](https://learn.microsoft.com/azure/storage/blobs/network-file-system-protocol-support-how-to)

[Instructions to install and use latest version of AZNFS · Azure/AZNFS-mount Wiki](https://github.com/Azure/AZNFS-mount/wiki/Instructions-to-install-and-use-latest-version-of-AZNFS)

[What is BlobFuse? - BlobFuse2 - Azure Storage | Microsoft Learn](https://learn.microsoft.com/azure/storage/blobs/blobfuse2-what-is)
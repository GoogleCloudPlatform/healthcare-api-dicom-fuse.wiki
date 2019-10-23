## Test stand:
* Google Cloud VM - Windows Server 2016 Datacenter
* DICOMFuse - [v1.0.4](https://github.com/GoogleCloudPlatform/healthcare-api-dicom-fuse/releases/tag/v1.0.4)
* WinFsp - [2019.2](https://github.com/billziss-gh/winfsp/releases/tag/v1.4.19049)
* SSD - 100 GB 
* CPU - 12 vCPUs 2.2GHz
* Memory - 15 Gb
* VM location - europe-west2
* Dataset location - europe-west2
* Files count - 1000
### Throughput test results:
| File size MiB | Upload rate - 1 thread MiB/s | Upload rate - 5 thread MiB/s | Upload rate - 16 threads MiB/s |
| ------- | -------- | ------ | -------- |
| 0,99    | 26,83    | 52,25  | 59,77    |
| 20,84   | 50,57    | 50,6   | 50,7     |

> Note: for small files, you should use more threads. DICOMFuse supports a maximum of 16 threads on Windows.
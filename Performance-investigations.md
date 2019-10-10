## Client-side performance investigations
This test was implemented using Java [VisualVM](https://visualvm.github.io/) profiler and benchmark to get client-side DICOMFuse performance.
### Test stand:
* CPU - Core i5-7400
* SSD - M.2 Samsung 970 EVO Plus 250 GB 
* OS - Ubuntu 18.04 LTS
### Throughput test results:
| File size MiB | Download rate - 1 thread MiB/s | Upload rate - 1 thread MiB/s | Upload rate - 5 threads MiB/s | Upload rate - 50 threads MiB/s | Upload delay % | Response delay % |
| ------- | -------- | ------ | -------- | ------- | ------ | ----- |
| 0,99    | 1        | 0,5    | 3,59     | 21,74   | 55     | 45    |
| 20,84   | 10,18    | 6,91   | 18,61    | 22,37   | 86,3   | 13,7  |
### Average CPU usage for uploading test results:
| File size MiB | CPU usage - 1 thread % | CPU usage - 5 threads % | CPU usage - 50 threads % |
| ------- | -------- | ------ | ------ |
| 0,99    | 5        | 10     | 35     |
| 20,84   | 5        | 20     | 25     |
### Conclusion:
The bottleneck of using 50 threads is network throughput. The larger the file size, the higher the transfer rate. For small files, you should use more threads to get better performance. Because of small files, most of the time upload thread waits for a response from the server where DICOM files parse. DICOMFuse supports up to 50 threads without any issues.
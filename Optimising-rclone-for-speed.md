run rclone with following options:
```
--checkers=32 --transfers=32 --multi-thread-streams=8 --checksum --s3-disable-checksum --s3-upload-concurrency 8 --s3-chunk-size 500M 
```
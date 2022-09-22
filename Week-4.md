## Copying/Downloading Objects from S3

`aws s3 cp [source] [destination]`

![image](https://user-images.githubusercontent.com/70776282/191844869-cb1caa6d-09a5-4c70-9ab2-ee12bb919494.png)


If the object is encrypted with a client key, use the following options:

`--sse-c --sse-c-key [key]`
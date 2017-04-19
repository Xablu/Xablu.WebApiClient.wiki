Need to upload rather a rather large set of data? And you would love to have some feedback for the user? Then you can use the upload progress functionality from the WebApiClient.

The way it works is as following: the httpContent can be read as a stream. By passing in this stream to the ProgressStreamContent and adding the correct headers the same httpcontent can be send as a stream and the bytes that are send by using that request can be counted because its a stream.

The implementation of the ProgressStreamContent is based on the one from ModernHttpClient.
Example of usage would be:

```c#
async Task myCall()
{
         await apiClient.PostAsync<MultipartFormDataContent, byte[]>(Priority.UserInitiated, uri.Resolve(), content, HandleUploadProgress).ConfigureAwait(false);
}  

void HandleUploadProgress(long bytes, long totalBytes, long totalBytesExpected)
{
            float percentage = ((float)totalBytes / (float)totalBytesExpected) * 100f;

            UpdateThings(percentage);
}
```
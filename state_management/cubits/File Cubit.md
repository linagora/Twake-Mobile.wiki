## Cubits: File Cubit
This cubit is responsible for keeping track of the files, that are being uploaded/downloaded to/from channel.

**Task performed by this cubit:**
- File upload (as multipart-form-data)
- File download (using Dio)
- Keeping the list of uploads before sending the message (act like an accumulator)
- Provide the twacode formatted list of uploaded files on demand


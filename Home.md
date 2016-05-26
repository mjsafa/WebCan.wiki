# WebCan
WebCan is a Javascript & HTML component to enable scanning for web applications:

# WebCan Main Methods


# EVENTS

### uploadImageSuccessful
Called when one image is successfully uploaded to upload url specified in WebCan options.

Event parameters:
*  **requestKey**
*  **imageIndex**
*  **response**: response data from upload server

***

### uploadImageError
Called when Upload of one of images failed.

Event parameters:
*  **requestKey**
*  **imageIndex**
*  **errorCode**: Response Error code from server
*  **response:** Response from upload server

***

### uploadImageProgress
Called when one image is uploading and some more portions is uploaded.

Event parameters:
*  **requestKey**
*  **imageIndex**
*  **percentage:** uploaded percentage

***

### uploadAllImagesSuccessful
Called when all images are uploaded successfully.

Event parameters:
*  **requestKey**

***

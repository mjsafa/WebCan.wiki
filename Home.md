# WebCan
WebCan is a Javascript & HTML component to enable scanning for web applications:

# WebCan Main Methods
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
## uploadAllImages
method params:
*uploadOptions: an object containing these key and values: 
 name | value 
--- | --- 
 uploadUrl(optional) | url for upload server (WebCan.Options.uploadUrl will be used if not specified)
uploadType| Type of upload to be separated images('SINGLE_IMAGES'), multiPage Tiff('MULTI_PAGE_TIFF'), Or PDF('PDF')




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
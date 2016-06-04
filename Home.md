# WebCan
WebCan is a Javascript & HTML component to enable scanning for web applications:

# WebCan Main Methods


## uploadAllImages
method params:
*uploadOptions: an object containing these key and values: 

 name | value 
 --- | --- 
 uploadUrl(optional) | url for upload server (WebCan.Options.uploadUrl will be used if not specified)
 uploadType | - separated images : **'SINGLE_IMAGES'** <br/> - Multi Page Tiff: **'MULTI_PAGE_TIFF'** <br/> - PDF: **'PDF'**




# EVENTS


##Scan Events

##scanCompleted
fired when a scan process is completed (every)
Params:
* **scanResult:** represents an object of type: "webcan.capture.scan.model.ScanResult"

##Upload Events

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

### uploadImageStarted
Called when image uplaod started

Event parameters:
*  **requestKey**
*  **imageIndex**

***

### uploadImageCompleted
Called when image upload completed (whether with error or success result)

Event parameters:
*  **requestKey**
*  **imageIndex**

***

### uploadAllImagesStarted
Called when upload of all images started

Event parameters:
*  **requestKey**

***

### uploadAllImagesCompleted
Called when upload of all images completed (whether with error or success result)

Event parameters:
*  **requestKey**

***

###uploadAllImagesError

* **requestKey**
* **uploadOptions**
* **imageIndex:** which image's upload failed.

***

###addImageToMultiPageTiffSuccessful
Called when one image is successfully added to multipage tiff file.

Event Params:
* **requestKey**
* **imageIndex**

***

###addImageToMultiPageTiffError
Called when one image could not be added to multipage tiff file

Event Params:
* **requestKey**
* **imageIndex**
* **errorCode**

***

###addImageToMultiPageTiffCompleted
Called when one image could not be added to multipage tiff file

Event Params:
* **requestKey**
* **imageIndex**
* **errorCode** (only if operation is failed)

***

###addAllToMultiPageTiffSuccessful
Called when one image is successfully added to multipage tiff file.

Event Params:
* **requestKey**

***

###addAllToMultiPageTiffCompleted
Called when request to add all images to multipage tiff is completed (whether Succeed or failed)

Event Params:
* **requestKey**

***

###addAllImagesToMultiPageTiffStarted
Called when a request to start to add all images to multipage tiff is sent

Event Params:
* **requestKey**

***

###saveImageSuccessful
Called After image is saved to file successfully (after rotate and crop).

Event Params:
* imageIndex
* requestKey

***
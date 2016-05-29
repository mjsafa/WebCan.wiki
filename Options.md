#WebCan Initialization Options

###defaultScannerSource
A String containing full name of twain source to set as default selected scanner

###defaultImageFormat
Specify default Image Format for scan (JPG, TIFF, etc.)

---

##Upload Params

###uploadParamName
The Parameter name of the file in upload request

###uploadUrl
Url for upload service

###uploadParams
This Object specify custom params to set in upload request.

###uploadSequenceType
For 'SINGLE_PAGE' upload type specifies how to send individual images:

* **'ASYNC'** : sends all images asynchronously (not yet implemented)
* **'SEQUENCE'** : sends images one after another
* **'ONE_REQUEST'** : sends all images in one large request

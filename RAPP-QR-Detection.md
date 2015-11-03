#Methodology

A QR code (Quick Response code) is a visual two dimensional matrix, firstly introduced in Japan’s automotive industry. A QR is a kind of barcode, with the exception that common barcodes are one dimensional, whereas QRs are two dimensional, thus able to contain much more information. As known, several types of data can be encoded in a barcode or QR, such as strings, numbers etc. The QR code has become a standard in the worldwide consumers’ field, as they are widely used for product tracking, item identification, time tracking, document management and general marketing. One of the main reasons behind its widespread is that efficient algorithms are developed that provide real-time QR detection and identification even from mobile phones. It should be stated that QR tags can have different densities, therefore include different amount of information.

[[images/qr_sample.png]]

A QR consists of square black and white patterns, arranged in a grid in the plane, which can be detected by a camera in order to perform the decoding process. Regarding the RAPP implementation, a ROS node was developed that uses the well-known ZBar library, in conjunction to OpenCV for image manipulation. 

#ROS Services

##Face detection 
Service URL: ```test```

Service type:
```bash
test
``` 

#Launchers

##Standard launcher

Launches the **test** node and can be launched using
```
roslaunch test
```

#HOP services

## URL
```DOMAIN:9001/hop/test ```

## Input / Output

```
Input = {
 test
}
```
```
Output = {
  test
}
```

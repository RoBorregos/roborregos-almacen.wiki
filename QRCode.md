# NPM Package
The selected package was [qrcode](https://www.npmjs.com/package/qrcode) for NPM because is one of the most used QRcode generators and has a very good documentation.
## Javascript class
For the QrCode there is an important assignment that is the following

` 
componentDidMount() {
        QRCode.toCanvas(document.getElementById('canvas'), this.idQR, function (error) {
            if (error) console.error(error);
        });
    }
`

It shows in the current canvas the selected idQR that is constructed by class.

# Python Script
## Required Package
### CV2
OpenCV is one of the more used computer vision packages for python. We selected openCV because it can successfully read the camera, recognize the QRcode data, and optionally show the video with the QR Code labeled.
* Capturer
We have to select the input image as a video capture

`videoCapturer = cv2.VideoCapture(0)`

Create a QRDetector object

`QRdetector = cv2.QRCodeDetector()`

While we have access to the camera the code will be constantly trying to find a QRcode

`VideoOn = True
while VideoOn:`

Detect a QrCode in the current frame using OpenCV

`    _, QRImage = videoCapturer.read()
    QRdata, QR, _ = QRdetector.detectAndDecode(QRImage)`

We can optionally and for debugging purposes print the data found and the QR boxed.

` for i in range(len(QR)):
            cv2.line(QRImage, tuple(QR[i][0]), tuple(QR[(i+1) % len(QR)][0]), color=(255,
                     0, 255), thickness=2)
        cv2.putText(QRImage, QRdata, (int(QR[0][0][0]), int(QR[0][0][1]) - 10), cv2.FONT_HERSHEY_SIMPLEX,
                    0.5, (0, 255, 0), 2)`

Only if the data is a valid uuid we print succes which means we will open the warehouse

`API_response = showdelrevpy(QRdata)
            #check if is a valid reservation
            if(API_response.json().get('data')):
                print("Success, opening warehouse")`

## Considerations
The qrcode script has only been tested in Ubuntu 18.04 with python3
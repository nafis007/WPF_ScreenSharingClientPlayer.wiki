Welcome to the WPF_ScreenSharingClientPlayer wiki!

//this is the WPF Version of the previous WinForm Version[WinFormVersion](https://github.com/nafis007/RTA-Screen-Sharing-Player-Client)

CODEC : MjpegProcessor

# DisplayForm

This is a very simple form application. It has a picture box, a text field and a play button.

**private void playSharedScreen() :**

This initializes an MjpegDecoder objec. It parses the stream from the URL given in the text field and calls the FrameReady function. 

**private void mjpeg_FrameReady(object sender, FrameReadyEventArgs e) :**

This takes the images from the picture box.

<br>

# Running this project :
First we need to follow the procedures described here : [First follow these steps](https://github.com/nafis007/RTA-Desktop-Screen-Sharing/wiki)
Then we just need to start the solution of this project and paste the server URL in the text box and hit the play button.
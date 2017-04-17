Welcome to the WPF_ScreenSharingClientPlayer wiki!

//this is the WPF Version of the previous WinForm Version[WinFormVersion](https://github.com/nafis007/RTA-Screen-Sharing-Player-Client)

CODEC : MjpegProcessor

# DisplayForm

This is a very simple form application. It has an Image box, a text field and a play button.

**private void playSharedScreen() :**

This initializes an MjpegDecoder object. It parses the stream from the URL given in the text field and calls the FrameReady function. 

**private void mjpeg_FrameReady(object sender, FrameReadyEventArgs e) :**

This takes the images from the Image box.

<br>

# Running this project :
Firstly, we need to follow the procedures described here : [First follow these steps](https://github.com/nafis007/RTA-Desktop-Screen-Sharing/wiki)

Then we just need to start the solution of this project and paste the server URL(with port number) in the text box and hit the play button.

The Server's Screen should be displayed now.
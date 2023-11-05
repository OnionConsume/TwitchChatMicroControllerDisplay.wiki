Welcome to the TwitchChatMicroControllerDisplay wiki!

### Step 1: Obtain Twitch OAuth Token
1. If you don't have one already, you'll need to obtain a Twitch OAuth token for your bot. 
2. Navigate to the Twitch Developer site and log in to your account.
3. Create a new application to obtain the required OAuth token. 
4. Make sure to follow the instructions carefully to generate the token.
5. Check the youtube video, if you cannot find it. 
https://www.youtube.com/watch?v=dJwrFcBKvJw

### Step 2: Hardware Connections
1. Connect your ESP8266 microcontroller to the OLED screen. 
2. Ensure that the necessary pins are correctly connected for the communication interface you are using (e.g., SDA and SCL for I2C).

### Step 3: Configure Wi-Fi Credentials
1. In the code, locate the lines where the Wi-Fi credentials are specified:
   ```cpp
   const char* ssid = "Wifi"; // put your own wifi SSID / Name here
   const char* password = "Broodje"; // Put your wifi password here
   ```
2. Replace `"Wifi"` with your actual Wi-Fi network SSID and `"Broodje"` with your Wi-Fi password.

### Step 4: Twitch Configuration
1. Replace the placeholder with your Twitch OAuth token:
   ```cpp
   const char* oauth = "awda212rw3fg132t123123"; // put your Twitch Oauth token here
   ```
2. Replace the channel name with your own channel name:
   ```cpp
   const char* channel = "#GAMINGHOUND"; // example put your channel name in here
   ```

### Step 5: Upload the Code
1. Connect your ESP8266 to your computer and open the Arduino IDE.
2. Make sure the necessary libraries (Wire, Adafruit_GFX, Adafruit_SSD1306, ESP8266WiFi) are installed.
3. Open the provided code in the Arduino IDE and make the necessary modifications.
4. Upload the code to your ESP8266 microcontroller.

### Step 6: Monitor Serial Output
1. Connect your microcontroller to your computer via USB.
2. Open the serial monitor in the Arduino IDE to view any debug information and ensure the Wi-Fi and Twitch connections are established without any errors.

### Step 7: Test the Display
1. Make sure your ESP8266 is connected to your Wi-Fi network.
2. Check the OLED screen to verify that the messages received from your Twitch channel are being displayed correctly.

### Step 8: Error Handling and Debugging
1. Test the code thoroughly to ensure it works as intended.
2. Handle potential errors, such as network disconnections or errors from the Twitch IRC server, gracefully within the code.

By following these steps, you can successfully set up the provided code with Twitch and your microcontroller. Make sure to test the code thoroughly and handle any errors that may arise during the process.
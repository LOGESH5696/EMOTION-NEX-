# EMOTION-NEX-
A real-time facial emotion detection system using webcam input, Face-API.js, and Socket.IO for live client-server communication, delivering mood-based content recommendations.

## How it Works
The Face API Python application utilizes Flask, a web framework for Python, to host a web server. It also utilizes the MediaDevices API and Canvas API provided by modern web browsers to capture the camera input and display the results in real-time.

When the web page is loaded, it establishes a websocket connection with the Flask server. The server continuously captures frames from the camera input and performs facial emotion detection using the Face-API.js library and TensorFlow.js. The results are then sent back to the client through the websocket connection and displayed on the web page.

The Face-API.js library provides pre-trained models for facial detection and emotion classification, which are downloaded and used locally in this repository.

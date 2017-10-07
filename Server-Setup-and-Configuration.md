You need a websocket server that can handle the connection and data.

I choose to do it what way, so the Panel could be used much more flexible.

Say you want to use it with different types of video mixers you just have to run another server script instead of uploading a new firmware to the Arduino. Also the Arduino is fairly limited in resources and the script can run on a much more powerful Raspberry Pi or a laptop/pc. You can also combine multible types of output e.g. control a few websocket based overlays  + tcp socket based vmix + tcp based ATEM.
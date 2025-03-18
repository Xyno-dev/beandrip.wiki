The Installation of Beandrip is a little annoying, but I'm working on making it easier.

1. Install the latest version of CircuitPython for your [Raspberry Pi Pico W](https://circuitpython.org/board/raspberry_pi_pico_w/) or [Raspberry Pi Pico 2 W](https://circuitpython.org/board/raspberry_pi_pico2_w/) ([Installation instructions here](https://learn.adafruit.com/getting-started-with-raspberry-pi-pico-circuitpython/circuitpython))

2. Download the [`code.py`](https://github.com/Xyno-dev/beandrip/blob/main/src/code.py) and [`beanscript.py`](https://github.com/Xyno-dev/beandrip/blob/main/src/beanscript.py) files

3. Plug your Pico (2) W in (and manually mount it if necessary) and open the `CIRCUITPY` drive

![image](https://github.com/user-attachments/assets/56c2ff1b-ee6c-41e7-b711-a1e58d9f896a)

4. Copy the `code.py` and `beanscript.py` files to the `CIRCUITPY` drive

5. Create a `secrets.py` file inside the `CIRCUITPY` drive. This is where you will store your WiFi SSID and Password.

6. Open the `secrets.py` file in your favourite text editor or IDE, and use the following structure to add your WiFi SSID and Password:

```python
secrets = {
    'WIFI_SSID': 'Put your WiFi SSID (WiFi name) here',
    'WIFI_PASSWORD': 'Put your WiFi password here'
}
```

And there you go! Beandrip is now installed on your Pi Pico (2) W, and you're now ready to start writing payload scripts!
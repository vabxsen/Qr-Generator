# QR Generator

A tiny Python script that turns any link into a QR code and saves it as a picture.

## Use it

1. Install [Python](https://www.python.org/downloads/), then the library that draws the code:

   ```bash
   pip install "qrcode[pil]"
   ```

2. Save this as `make_qr.py`, with your own link and file name:

   ```python
   import qrcode as qr

   img = qr.make("https://github.com/vabxsen")  # Your link
   img.save("my-code.png")                      # The picture's name
   ```

3. Run it:

   ```bash
   python make_qr.py
   ```

The QR code appears as `my-code.png` in the same folder.

> **Don't name the file `qrcode.py`.** That's also the library's name, so Python would load your file instead of the library and stop with an error.

## Where's the code?

The original script is on the [`master` branch](https://github.com/vabxsen/Qr-Generator/tree/master). It's called `qrcode.py` there, so rename it before you run it.

---

Made by [Vaibhav Sen](https://vabxsen.vercel.app)

# QR Generator

A tiny Python script that turns any link into a QR code and saves it as a picture.

## Use it

1. Install [Python](https://www.python.org/downloads/), then the library that draws the code:

   ```bash
   pip install "qrcode[pil]"
   ```

2. Download [`make_qr.py`](make_qr.py) and open it in any text editor. Put your link and a file name between the quotes:

   ```python
   import qrcode as qr
   img = qr.make("https://github.com/vabxsen")  # Paste the link here
   img.save("my-code.png")  # Name your img here with .png at last
   ```

3. Run it from the folder it's in:

   ```bash
   python make_qr.py
   ```

The QR code appears as `my-code.png` in the same folder.

> **Don't rename the script to `qrcode.py`.** That's also the library's name, so Python would load the script instead of the library and stop with an error.

---

Made by [Vaibhav Sen](https://vabxsen.vercel.app)

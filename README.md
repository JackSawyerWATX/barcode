# Barcode Generator

A simple Python script that generates and displays an EAN13 barcode with enhanced color contrast.

## Features

- Generates an EAN13 barcode from a numeric code
- Saves the barcode as an image file
- Enhances the color contrast of the barcode for better visibility
- Displays the resulting barcode image

## Requirements

- Python 3.x
- `python-barcode` library
- `Pillow` (PIL) library

## Installation

Install the required dependencies:

```bash
pip install python-barcode Pillow
```

## Usage

Run the script:

```bash
python main.py
```

The script will:
1. Generate an EAN13 barcode for the code `002819338156`
2. Save it as `ean13_barcode.png`
3. Enhance the image color contrast by 4x
4. Display the barcode in your default image viewer

## Customization

To generate a barcode for a different EAN13 code, modify the code parameter in `main.py`:

```python
code = EAN13(
  "YOUR_EAN13_CODE_HERE",
  writer = ImageWriter()
)
```

**Note:** EAN13 codes must be exactly 13 digits.

To adjust the color enhancement level, modify the `enhance()` parameter:

```python
img = ImageEnhance.Color(img).enhance(X)  # X is the enhancement factor
```

- Values < 1.0 decrease color saturation
- Value = 1.0 keeps original colors
- Values > 1.0 increase color saturation

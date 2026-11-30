# txt_to_img: synthetic Khmer text-line images for OCR

Turns plain Khmer text into labelled text-line images for training an OCR recognition model. The output is ready for [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) recognition training: train/val image folders, label files and a character dictionary.

<!-- Add a few sample images here (clean, blurred, noisy, noise_blur) -->
<!-- ![Samples](docs/samples.png) -->

## What it does

1. Reads every `.txt` file in the input folder (`important/` holds about 300 sample Khmer text files).
2. Splits the text into words with [khmer-nltk](https://github.com/VietHoang1512/khmer-nltk) and groups them into short lines of 3–8 words.
3. Renders each line in Khmer fonts (Khmer OS, Battambang, Moul) at random sizes (28–36 px) on a 600 × 80 image.
4. Makes **4 versions** of every line: `clean`, `blurred`, `noisy` and `noise_blur`, so the model learns to read poor scans.
5. Splits the data into train/validation (15% validation) and writes PaddleOCR label files.

## Output

```
V4_genimage/
├── train/                     # training images
├── val/                       # validation images
└── labels/
    ├── labels_full_dataset.csv
    ├── train_rec.txt          # "train/khmer_img_<id>_<variant>.png<TAB>label"
    ├── val_rec.txt
    └── khmer_char_dict.txt    # one character per line
```

## Run

```bash
pip install opencv-python pillow pandas numpy scikit-learn khmer-nltk
python create_image.py
```

Settings are at the top of `create_image.py`:

| Setting | Default | Notes |
|---|---|---|
| `text_input_folder` | `"more_important"` | Change to `"important"` to use the sample texts in this repo |
| `output_root_folder` | `"V4_genimage"` | Where images and labels are written |
| `font_paths` | 3 fonts in `Font/` | Add more `.ttf` Khmer fonts for more variety |
| `font_size_range` | `(28, 36)` | |
| `image_size` | `(600, 80)` | Width × height |

## Related

- [reah_ocr](https://github.com/chestharastan/reah_ocr): CNN + BiLSTM + CTC Khmer OCR trained on data like this
- [thaocr](https://github.com/chestharastan/thaocr): Khmer recognition system

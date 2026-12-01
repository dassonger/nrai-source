# NRAI

NRAI is a command-line tool for macOS that recognizes handwritten digits and multi-digit numbers in images. It comes with built-in digit templates, and you can add your own labeled examples. When digits touch, NRAI may ask you to check its prediction.

## Quick start

You'll need macOS and Python 3.10 or later. NRAI uses the Python standard library and built-in macOS tools to process images.

Download the [source archive](./nrai-source.zip). Open Terminal in the folder where you saved it and run these commands.

```sh
unzip nrai-source.zip
cd nrai-source
mkdir -p numbers
```

Place an image of a handwritten number in the `numbers/` folder. From the `nrai-source` folder, run the recognition tool.

```sh
sh Start.command
```

If NRAI asks you to review a prediction, press Enter to accept it or type the correct number and press Enter. NRAI saves predictions to `predictions.jsonl` and logs processing steps to `project_1.log`. It keeps processing the images until you press Ctrl+C.

The archive also includes instructions in English, Russian, Chinese, and Arabic for training NRAI on your own images.

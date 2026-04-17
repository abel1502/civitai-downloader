[English](README.md) | [日本語](README_JP.md)

# Civitai Downloader
![image](https://github.com/user-attachments/assets/a91e16d0-97ad-4d89-943c-247145ed474b)

## Overview
This is an extension that allows you to download preview images and metadata along with models when downloading from Civitai.

## Installation
1. Install TamperMonkey on your browser.
2. Access the following URL:
   [https://github.com/abel1502/civitai-downloader/raw/main/civitai-downloader.user.js](https://github.com/nihedon/civitai-downloader/raw/main/civitai-downloader.user.js)
3. Follow the instructions from TamperMonkey to install.
4. Open TamperMonkey settings (global, not per-script).
5. In **General**, set *Config Mode* to *Advanced*.
6. Scroll down to **Downloads BETA**, set *Download Mode* to *Browser API*.
7. Add `/\.(info|pt|ckpt|safetensors)$/` on a new line to the *Whitelisted File Extensions*.
8. Click *Save* right below the text field.

## Usage
After installing the extension, access the model page on Civitai. The download button will change to rainbow colors. Click the rainbow download button to download the preview images and metadata along with the model.

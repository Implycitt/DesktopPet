<div align="center">

  # DesktopPet

  <img src="images/cat.gif" />

  ---

  ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
  [![PyPI](https://img.shields.io/badge/PyPI-3775A9?logo=pypi&logoColor=fff)](#)
  [![uv](https://img.shields.io/badge/uv-261230.svg?logo=uv&logoColor=#de5fe9)](#)

</div>

This project contains a small experiment I did with drawing assets in aseprite, animating them, and putting them into a transparent window on your screen to create the virtual pet. Originally, I saw a video of someone doing this, as linked below, and wanted to try it myself but in python.

## Installation

### Compiling from source

1. Make sure that you have [python](https://python.org) installed.

2. Clone the repository
```sh
git clone https://github.com/Implycitt/DesktopPet.git
```
3. Install the dependencies
```sh
# uv
uv sync

# pip
pip install -r requirements.txt
```
4. Run the main script
```sh
# uv
uv run desktoppet

# regular python
python3 -m pip install -e .
desktoppet
```

### Running the executable

Alternatively, you can download the executable from the [releases page](https://github.com/Implycitt/DesktopPet/releases) and run it.

## Sources

* The project was originally inspired from [this youtube video](https://www.youtube.com/watch?v=x8BO9C6YtlE&t=315s).
* [This article](https://medium.com/analytics-vidhya/create-your-own-desktop-pet-with-python-5b369be18868) was also helpful while writing the scripts.
* [This video](https://www.youtube.com/watch?v=E6My4nxW2_k) shows someone more talented than me making a better version in Godot.

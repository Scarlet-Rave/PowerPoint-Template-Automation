# PowerPoint Template Automation

**This application transfers existing slides into a new PowerPoint template, without manual copying and pasting.**

Upload two files: Your existing slides and the template you want to use. The application copies the content, centres it on each slide, and creates a new PowerPoint file for you to download.

I developed this project during my internship.

## Screenshot

The screenshot uses sample data. This repository provides the source code only. The application is not hosted for public use.

![The application after transferring sample slides](docs/screenshots/app.png)

## Getting started

**Requirements:** Python.

```bash
git clone https://github.com/Scarlet-Rave/PowerPoint-Template-Automation.git
cd PowerPoint-Template-Automation
pip install -r requirements.txt
streamlit run app.py
```

## How to use it

1. Upload the PowerPoint file that contains your content (File A).
2. Upload the template (File B). It must contain at least one slide.
3. Enter a name for the new file.
4. Click **Start Transfer**, then download the result.

## Important notes

- The application works best with text boxes, simple shapes and pictures.
- Charts, videos, animations and SmartArt may not be copied correctly.
- The original fonts and colours are kept. They are not changed to match the template.

## Project structure

All of the code is in `app.py`:

| Section | File Location |
| --- | --- |
| Page text and buttons | The top of the file |
| How content is copied | `copy_shapes_exact` |
| How content is centred | `center_shapes_on_slide` |
| Order of the process | `Main Process` |

**Built with:** Python, Streamlit and python-pptx.

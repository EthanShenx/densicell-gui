# DensiCell GUI

This repository runs the DensiCell microscopy GUI on Streamlit Community Cloud. The app uses the released Python package and its bundled nuclear-density model. Visitors can try the two example fields or upload images for analysis on the server.

[Illustrated GUI tutorial](https://ethanshenx.github.io/densicell-docs/gui-version.html) · [DensiCell on PyPI](https://pypi.org/project/densicell/)

## Deployment

The Community Cloud entrypoint is `streamlit_app.py` on `main`. The deployment uses Python 3.12. A successful DensiCell release that changes the runtime updates the version in `requirements.txt`. Community Cloud rebuilds the app when the dependency file changes.

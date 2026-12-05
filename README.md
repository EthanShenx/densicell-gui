# DensiCell GUI

**[Open DensiCell GUI](https://densicell-gui-version.streamlit.app/)** to try the two example fields or upload a microscopy image. No installation is needed.

This repository runs DensiCell on Streamlit Community Cloud. The app analyzes images on the server using the released Python package and its bundled nuclear-density model.

[Illustrated GUI tutorial](https://ethanshenx.github.io/densicell-docs/gui-version.html) · [DensiCell on PyPI](https://pypi.org/project/densicell/)

## Deployment

The Community Cloud entrypoint is `streamlit_app.py` on `main`. The deployment uses Python 3.12. A successful DensiCell release that changes the runtime updates the version in `requirements.txt`. Community Cloud rebuilds the app when the dependency file changes.

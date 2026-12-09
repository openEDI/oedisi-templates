# oedisi-templates

Template JSONs, accompanying Jupyter notebooks for OEDISI use cases supported by the frontend, and metadata for private components.

## Layout

Each template has its own directory under `templates/`, named after its source filename (without `.json`), containing `template.json` and `notebook.ipynb`. Each template's `category` must use one of the values listed in [`settings.json`](./settings.json). The same file records compatible repository versions.

Templates with analysis notebooks keep their content; templates without one have a valid empty Python notebook.

Run-specific notebooks, Jupyter checkpoints, and notebook backups are not included.

## Validation

GitHub Actions checks that every direct template folder contains both `template.json` and `notebook.ipynb`, and that each template's category is valid, on pull requests, pushes to `main`, and manual runs.

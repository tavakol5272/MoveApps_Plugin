## environment.yml

MoveApps uses Conda as library manager for Python Apps. All libraries the App
needs are listed in `./environment.yml`; Python Apps do not list dependencies
in `appspec.json`. Read
[Step 8: Store environment dependencies](https://docs.moveapps.org/#/create_py_app?id=step-8-store-environment-dependencies).

- Fetch the current
  [template `environment.yml`](https://github.com/movestore/Template_Python_App/blob/main/environment.yml)
  and start from it.
- Keep the template's `channels` and the libraries the SDK needs. Always use the current template
  as the source.
- Keep the template's `python=` version unless a library the App needs does
  not support it. In that case tell the user, and ask before changing it.
- Add every third-party library from the final library list (after
  **Produce `app/app.py`**) and every library imported by
  `tests/app/test_app.py`. Use the conda-forge package name, which can differ
  from the import name (e.g. `scikit-learn` for `sklearn`).
- Do not add standard-library modules.
- Pin a version (e.g. `- shapely>=2.0`) only when the App needs a specific
  version and you can say why; tell the user the reason. Do not invent version
  numbers.
- Follow the pip rule in `references/Packages.md`; do not add a `pip:` section
  on your own.
- Do not change the `name:` field.
- After presenting the file, tell the user to update their local Conda
  environment, e.g. `conda env update -n APP_NAME --file environment.yml`, or
  to create it again, and to run `python sdk.py` once to check that the
  environment works.

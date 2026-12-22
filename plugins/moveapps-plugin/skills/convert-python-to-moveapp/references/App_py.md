## app/app.py

  `app/app.py` is the entrypoint for the App logic. MoveApps instantiates the
  class `App` from this file and calls its hook `execute()` during a Workflow
  run that includes the App. The method must accept and return the App's
  declared MoveApps input/output types. Read `references/io-types.md` and follow
  the requirements of the IO type used by the App.

  - Read the official [Writing the Python App code](https://docs.moveapps.org/#/copilot-python-sdk)
    page and the [Hello World Python App](https://docs.moveapps.org/#/hello_world_py_app)
    example.
  - See the [current template `app/app.py`](https://github.com/movestore/Template_Python_App/blob/main/app/app.py)
    and the [hook specification](https://github.com/movestore/Template_Python_App/blob/main/sdk/moveapps_spec.py)
    for the real structure. Use them for the structure only; do not copy the
    template's example logic (selecting a year, the example plot, the example
    auxiliary file) into the App.
  - The file must be `./app/app.py` and the class must be named `App`. Do not
    rename either.
  - Additional `.py` files in `./app/` can be imported into `app.py` (see
    **Scope** below).
  - `app/app.py` only runs inside a copy of the template: it imports the SDK
    (`from sdk.moveapps_spec import hook_impl`, `from sdk.moveapps_io import
    MoveAppsIo`) and helper modules as `from app.<module> import ...`. Do not
    write it as a standalone script, and do not change these import paths.
  - Keep the number of libraries as low as possible, as the documentation asks.
  - Use the final library decisions from **Check the required libraries** in
    `SKILL.md`.
  - Do not install libraries inside the code (`pip install`, `conda install`,
    `subprocess` calls to installers). Libraries come from `environment.yml`.
  - Do not change the working directory (`os.chdir()`), use module-level
    mutable global state for results, or rely on files outside the App bundle.
  - Do not assume the input and output types are the same.


  ### Before writing code, read these guidelines

  1. **Structure**
     The App follows the template's structure:
     ```python
     from sdk.moveapps_spec import hook_impl
     from sdk.moveapps_io import MoveAppsIo
     from movingpandas import TrajectoryCollection
     import logging


     class App(object):

         def __init__(self, moveapps_io):
             self.moveapps_io = moveapps_io

         @hook_impl
         def execute(self, data: TrajectoryCollection, config: dict) -> TrajectoryCollection
  ──── (120 lines hidden) ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   blocks;
       handle only expected and recoverable conditions explicitly. When the App
       cannot run (e.g. a required setting is invalid), raise an exception with
       a clear message; the SDK writes it to the error file.

  10. **OpenStreetMap access (Overpass API)**
      - If the source code queries OpenStreetMap/Overpass, read
        [Internal Open Street Map mirror](https://docs.moveapps.org/#/OSMmirror?id=internal-open-street-map-mirror).

  11. **App output**
      - Return the result at the end of `execute()`. Read
        [App Output](https://docs.moveapps.org/#/copilot-python-sdk?id=app-output).
      - If the App only creates artefacts (e.g. plots, tables) and does not
        change the data, return the input `data` unchanged, so the next App in
        the Workflow receives it.
      - **Artefacts:** get a valid path with
        `self.moveapps_io.create_artifacts_file("<file name>")` and save the file
        there with the usual library call (e.g. `fig.savefig(path)`,
        `df.to_csv(path)`). Read
        [Producing artifacts](https://docs.moveapps.org/#/copilot-python-sdk?id=producing-artifacts).
      - Only files are permitted as artefacts. If the App produces a folder,
        zip it as in the
        [example for zipping](https://docs.moveapps.org/#/copilot-python-sdk?id=example-for-zipping).
      - Close matplotlib figures after saving them (`plt.close(fig)`), and do
        not call `plt.show()`.
      - If processing legitimately leaves no output records, do not return the
        original unprocessed input as a fallback. Log a clear message and return
        `None`, as the template does; describe this in the README.
      - Before returning, verify that the result matches the declared output
        type and has kept the timestamp, track ID and projection information.

  ### Final check

  Before finishing `app/app.py`, verify that:

  - the file, class and hook follow the template structure;
  - every setting is read from `config` with its agreed `id`;
  - the returned object matches the declared output type, or is `None` for a
    no-data result;
  - for `MovingPandas.TrajectoryCollection` output, the track ID, timestamp and
    projection are carried in the same way as in the input;
  - no hard-coded column names or paths, library installation, `print()`,
    `plt.show()` or hidden global-state dependencies were introduced;
  - auxiliary files, artefacts, projections and time zones follow the linked
    MoveApps documentation;
  - every imported third-party library is in the final library list.

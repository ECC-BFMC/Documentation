New component
=============

When you want to implement some new feature, it's recommended to keep clean the project structure.

To facilitate the addition of new components to the project, utilize the ``newComponent.py`` script, located in the
``scripts`` folder. This script automates the process of creating the necessary files and directories for a new
component, adhering to the existing structure of the project.

Additionally, it adds the necessary import and initialization lines in ``main.py``, between the
``# ------ New component ... starts here ------#`` and ``# ------ New component ... ends here ------#`` markers.

**Utilizing the newComponent.py Script**

Here is how you can use the script:

1. Run it from the root of the Brain project (it can also be started from any other folder).

.. code-block::

   cd Brain
   python3 scripts/newComponent.py

2. Next, input the name of the new component (e.g. ``LaneDetection``).
3. When prompted, input the category of the component. This is the folder under ``src/`` where the component will be
   created (e.g. ``hardware``, ``utils`` or a new folder such as ``algorithms``).

.. note::
   Do not create components inside ``src/data``. That folder is a git submodule (shared with other projects), so
   changes made there are not part of your Brain repository.

The script generates:

- ``src/<category>/<name>/process<name>.py`` – a ``WorkerProcess`` with empty ``state_change_handler()`` and
  ``process_work()`` methods;
- ``src/<category>/<name>/threads/thread<name>.py`` – a ``ThreadWithStop`` with empty ``subscribe()``,
  ``state_change_handler()`` and ``thread_work()`` methods.

After running it, check ``main.py``:

- the generated lines must be **indented** inside the ``if __name__ == "__main__":`` block, like the code around them;
- add the new ``<name>_ready`` event to ``allEvents``, so the start-up waits for your process.

To enable or pause your component depending on the driving mode, see :doc:`The State Machine <stateMachine>`.

Running on a PC
===============

The Brain project can run on a computer without the car. In **development mode** the Nucleo serial port and the
Raspberry Pi camera are replaced by simulators (found in the ``sim/`` folder):

- the simulated Nucleo answers the serial commands and periodically sends battery, consumption, IMU and resource data;
- the simulated camera produces offline frames, so the camera streams and the recording work as on the car.

This is useful to develop new components, try the dashboard or run the tests before deploying to the car.

LocSys API key
--------------

The traffic communication client needs the LocSys API key of your team. It is read from the ``.env`` file in the
root of the project:

.. code-block:: bash

    cp .env.example .env

Then replace ``YOUR_API_KEY`` in ``TRAFFIC_DEVICE_TOKEN="YOUR_API_KEY"`` with your key. The setup script creates
``.env`` automatically if it does not exist yet (an existing one is kept).

Docker Compose reads ``.env`` automatically. When running natively, ``main.py`` only sees the
``TRAFFIC_DEVICE_TOKEN`` environment variable, so load the file first (see below).

Option 1 – Docker
-----------------

From the root of the Brain project:

.. code-block:: bash

    docker compose up --build

This starts two containers: the Brain (backend on port **5005**) and the Angular dashboard (port **4200**).
Open the dashboard at http://localhost:4200. Stop everything with ``Ctrl+C`` or ``docker compose down``.

The Brain container always starts with ``--dev``. To disable it, remove ``--dev`` from the ``CMD`` line of the
``Dockerfile`` and rebuild with ``docker compose up --build``.

Option 2 – Native
-----------------

The setup script works on Linux and on Windows (through Git Bash). It creates a Python virtual environment in
``.venv``, fetches the ``src/data`` submodule, installs the Python requirements, the Angular CLI and the
frontend dependencies.

.. code-block:: bash

    git clone https://github.com/ECC-BFMC/Brain.git
    cd Brain
    bash setup.cmd          # on Windows you can also double-click setup.cmd

Then start the Brain in development mode:

.. code-block:: bash

    set -a; source .env; set +a      # load the LocSys API key (Git Bash / Linux)
    source .venv/bin/activate        # on Windows (Git Bash): source .venv/Scripts/activate
    python main.py --dev

And, in a second terminal, the dashboard:

.. code-block:: bash

    cd src/dashboard/frontend
    npm start

Running the tests
-----------------

The unit tests are in the ``tests/`` folder:

.. code-block:: bash

    pytest

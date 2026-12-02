Services
========

Three services are installed on the Raspberry Pi to simplify configuration,
startup behavior, and development workflows.

angular-autostart
-----------------
This service automatically starts the frontend (dashboard) during boot.

Key points:

- The frontend starts once at boot, even if its code changes.  
- There is **no need to manually restart** the frontend after code updates.  
- This is especially useful during development, as frontend startup can take time.

Documentation for this service is available in the  
`angular-autostart README`_.

.. _angular-autostart README: https://github.com/ECC-BFMC/Brain/tree/master/services/angular-autostart

brain-autostart
---------------
This service waits for an incoming HTTP connection on the Angular frontend port.
Once a connection is detected, it automatically starts the Brain ``main.py`` script.

Key points:

- Primarily useful during demos.
- Runs ``main.py`` with the project's virtual environment (``/home/pi/Documents/Brain/.venv/bin/python``) and
  restarts it if it crashes. Paths and ports are configured in ``/opt/brain-autostart/config.env``.
- The LocSys API key (``TRAFFIC_DEVICE_TOKEN``) must be added to that ``config.env`` as well, since the service does
  not read the project's ``.env`` file.
- Can be disabled during active development if manual control is preferred.

Documentation is available in the  
`brain-autostart README`_.

.. _brain-autostart README: https://github.com/ECC-BFMC/Brain/tree/master/services/brain-autostart

rpi-wifi-fallback
-----------------
At boot, this service checks whether the Raspberry Pi can connect to a known Wi-Fi network.

Behavior:

- If a valid Wi-Fi connection **is available**, it connects normally (based on the prioritization of the networks).
- If **no Wi-Fi network is found**, it automatically starts a hotspot, allowing a computer
  or phone to connect to the Raspberry Pi.  
- After connecting, you may either:
  
  - remain on the hotspot (no internet), or
  - configure the Raspberry Pi to connect to a valid Wi-Fi network, directly from the dashboard settings menu
    (**Wi-Fi**) or with the ``add-wifi.sh`` helper.
- If a client connection drops later, the service falls back to the hotspot again.
- The hotspot is **BFMCDemoCar** / **supersecurepassword**, with the Raspberry Pi at **192.168.50.1**
  (configurable in ``config.env``).
- It uses NetworkManager and installs a narrowly scoped Polkit rule, so the dashboard (running as user ``pi``) can
  manage Wi-Fi profiles without root. Install it with ``bash install.sh`` from its folder and reboot. Re-run the
  installer after pulling updates, since the installed files live under ``/opt`` and ``/etc``.

Documentation is available in the  
`rpi-wifi-fallback README`_.

.. _rpi-wifi-fallback README: https://github.com/ECC-BFMC/Brain/tree/master/services/rpi-wifi-fallback

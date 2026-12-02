Testing the communication
=========================

The Traffic Communication client connects directly to the LocSys server
(``wss://locsys.boschfuturemobility.com``), so it can be tested from anywhere with internet access, using your
team's API key.

Testing the client on its own
-----------------------------

Run the client from the ``src/data/TrafficCommunication`` folder of the Brain project, after setting your API key in
the example section of ``processTrafficCommunication.py``:

.. code-block:: bash

    cd src/data/TrafficCommunication
    python3 processTrafficCommunication.py --device <your device id>

The example sends simulated position, rotation, speed and obstacle data and displays the location received from the
server. See :doc:`Traffic communication <TrafficCommunication>` for all the options.

Testing inside the Brain
------------------------

Start the Brain (on the car, or on a PC with ``python main.py --dev``) with the ``TRAFFIC_DEVICE_TOKEN`` environment
variable set, then switch the dashboard to **Auto** mode. The Traffic Communication process starts and the received
``Location`` messages appear on the dashboard map.

Using your own server
---------------------

The ``TRAFFIC_WS_URL`` environment variable points the client to a different server (``ws://`` or ``wss://``). This
can be used to connect to a local server that implements the same WebSocket protocol.

.. note::
   The simulated servers from the `Computer`_ repository implement the previous UDP/TCP protocol and are not
   compatible with the current WebSocket client.

.. _Computer: https://github.com/ECC-BFMC/Computer

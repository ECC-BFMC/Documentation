V2X - Vehicle to everything
============================

.. toctree::
   :maxdepth: 1
   :hidden:

   vehicletoeverything/TrafficCommunication
   vehicletoeverything/simulatedservers

* :doc:`Traffic communication system <vehicletoeverything/TrafficCommunication>`

  - How the TrafficCommunication system is working and how to interact with it

* :doc:`Testing without the competition setup <vehicletoeverything/simulatedservers>`

  - How to test the communication with the localization system before the competition.

The car communicates with the localization and live-traffic server (LocSys) over a secured WebSocket connection,
authenticated with the API key received by each team. The car only needs internet access to reach the server.

An API is given in the Brain project for interaction with the system, so that the participants can integrate this
functionality before arriving at the location.

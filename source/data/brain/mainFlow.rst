Main Flow
=========


Overview
--------

*The following diagram shows the connections between the different processes and
the Gateway. All the messages on the arrows can be prioritized as you see fit (General, Warning or Critical).
Camera frames do not travel through the Gateway; they are shared through the shared frame buffer.*

.. image:: ../../images/brain/Architecture.png
   :align: center
   :width: 80%


Deep dive
---------

++++++++++++++++++++++++
The starting point, Main
++++++++++++++++++++++++

The project consists of multiple processes that run concurrently. ``main.py`` creates all of them,
including the most important one - the Gateway. Which processes (or threads) are actually active at a given moment
is decided by the :doc:`State Machine <stateMachine>`, based on the current mode of the car.

``main.py`` accepts one optional argument, ``--dev``, which starts the project with a simulated Nucleo and a
simulated camera (see :doc:`Running on a PC <devMode>`).

The message queues are initialized first and they are listed based on priority.

  #. Critical
  #. Warning
  #. General
  #. Config

As mentioned, the queues can be used for prioritization of the messages. Critical, messages that are crucial to the functionality;
Warning, something that requires attention; general, for all the information; config, for subscribing/unsubscribing to
certain messages.

A fifth queue, **Log**, is not handled by the Gateway. It collects the log records of all the processes and sends them
to the dashboard console.

The start-up sequence is the following:

#. The queues and the shared state of the State Machine are created.
#. The Gateway is started.
#. The Dashboard, Camera, Traffic Communication and Serial Handler processes are created and started. Each one
   receives a *ready* event, which it sets once its threads are running.
#. After all the processes are ready, the State Machine sends the starting mode (``DEFAULT``).
#. ``main.py`` keeps listening for mode changes. The Traffic Communication process is the only one that is
   **started and stopped** by ``main.py`` (based on the ``traffic_com`` entry of the mode); the other processes stay
   alive and only pause/resume their threads.

New components created with the ``newComponent.py`` script are added between the
``# ------ New component ... starts here ------#`` and ``# ------ New component ... ends here ------#`` markers.

On ``Ctrl+C``, all the processes are stopped in reverse order, followed by the Gateway.


+++++++++++
The Gateway
+++++++++++
The GateWay is responsible with checking continuously the messages on all the different queues.

To subscribe to a certain message type, a specific message must be sent on the config queue, which
subscribes a Pipe to a specific message. From now on, each message of that type arrives, the gateway
will forward it to the registered pipe.

The un-subscribing to specific messages can be done the same way as the subscribing.

The Gateway also tells each sender how many subscribers its message currently has. This is exposed by
``messageHandlerSender.hasSubscribers()``, so a component can avoid producing data nobody reads.

On the checking of the queues prioritization can be given to the messages, such as discarding general ones if a critical
messages has arrived.


++++++++++++++++++
The Camera Process
++++++++++++++++++
The Camera Process takes on the crucial role of interacting with the
car's camera, which is the main sensor of the car.
This process has a thread that captures real-time images of the car's surroundings
on two different channels: ``mainCamera`` (big resolution) and ``serialCamera`` (small resolution, meant for
image processing).

The frames themselves do not travel through the queues. They are written into a **shared-memory ring buffer**
(``src/utils/sharedFrameBuffer.py``) and only a small notification is sent through the Gateway. A consumer
subscribes to ``mainCamera`` or ``serialCamera`` and reads the frame with a ``NotifiedFrameReader``:

.. code-block:: python

    from src.utils.sharedFrameBuffer import NotifiedFrameReader
    from src.utils.messages.allMessages import serialCamera

    self.cameraSubscriber = messageHandlerSubscriber(self.queuesList, serialCamera, "lastOnly", True)
    self.frameReader = NotifiedFrameReader()

    notification = self.cameraSubscriber.receive()
    if notification is not None:
        result = self.frameReader.read(notification)
        if result is not None:
            frame, timestamp, seq = result   # frame is a numpy array, ready for OpenCV

A stream is only captured while at least one component is subscribed to it.

The thread is also subscribed to the ``Brightness`` and ``Contrast`` messages, where other threads/processes can
send messages to modify some parameters of the camera.

One other message where the thread is subscribed, is the ``Record`` message, where start and stop recording commands
can be sent. The recordings are saved in ``runtime/recordings``.


+++++++++++++
The Dashboard
+++++++++++++
The Dashboard process is the backend of the web dashboard. It runs a Flask/Socket.IO server on port **5005**,
subscribes to all the main messages in the car and sends the data to the Angular frontend (port **4200**), from
which it also receives commands such as speed and steering, and sends them on their queue.

It also exposes the REST API used by the settings menu of the dashboard (Wi-Fi, code updates, firmware flashing and
calibration) and forwards the logs to the dashboard console.

This process enables remote controlling and data exchange. More details are in the :doc:`Demo section <../demo/explaining>`.


++++++++++++++++++++++++++
The Serial Handler Process
++++++++++++++++++++++++++
This process establishes and maintains a two-way conversation with the STM32 microcontroller embedded in our vehicle.
It sends commands to control the car's various functions, such as: speed set, steering angle set, enable battery data reading, enable IMU data
reading and much more... On the other thread instead, it receives information, such as "acknowledge" of the sent command, sensor data (such as "Rotation is...),
readings from the powerboard, and so on.

If the Nucleo is disconnected, the process keeps trying to reconnect and reports the connection state through the
``SerialConnectionState`` message.


+++++++++++++++++
The State Machine
+++++++++++++++++
The State Machine is a multiprocessing-safe singleton that manages the system's operating modes. It ensures that the car transitions correctly between different states and controls which processes are active in each mode.

It uses a **Transition Table** to validate all mode change requests, preventing invalid transitions.

**Modes:**

The system comes with several pre-defined modes (Default, Auto, Manual, Legacy, Stop), but you can add as many custom modes as needed.

For detailed instructions on how to add new modes, define transitions, and use the State Machine in your code, please refer to the :doc:`stateMachine` page.


+++++++++++++++++++++++++++++++++
The Traffic Communication Process
+++++++++++++++++++++++++++++++++
Explained in the :doc:`V2X section - traffic communication <../vehicletoeverything/TrafficCommunication>`.

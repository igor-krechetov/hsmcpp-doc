.. _platforms:

##################################
Platforms
##################################

.. contents::
   :local:


.. |ok| replace:: |:white_check_mark:|
.. |na| replace:: |:x:|


Most of the hsmcpp library's functionality is platform independent. But implementation of events dispatching, timers and multi-threading support highly depends on underlying OS. To allow support of various execution environments platform and framework specific parts were separated into an abstraction layer. Required abstractions include:

- mutex
- critical section
- semaphore


Supported Platforms
===================

Platform selection is done using **HSMBUILD_PLATFORM** build setting (see :ref:`Possible build options <gettingstarted-build-options>`). Depending on the provided value, some
dispatchers might not be available:

+----------+----------------------------+-----------------+----------+--------------------------------------------------------------+
| Value    | Supported Dispatchers      | Multi Threading |Interrupts| Description                                                  |
+==========+============================+=================+==========+==============================================================+
| posix    | STD                        | |ok|            | |ok|     | This is the default implementation of OS specific primitives |
|          +----------------------------+-----------------+----------+ based on standard C++ library. Any platform, that has a full |
|          | Glib                       | |ok|            | |ok|     | set of std features available (specifically threads and      |
|          +----------------------------+-----------------+----------+ synchronization) and is POSIX compliant, can be covered      |
|          | Glibmm                     | |ok|            | |ok|     | by this implementation.                                      |
|          +----------------------------+-----------------+----------+ For example: Linux, Integrity, etc.                          |
|          | Qt                         | |ok|            | |ok|     |                                                              |
+----------+----------------------------+-----------------+----------+--------------------------------------------------------------+
| qnx      | STD                        | |ok|            | |ok|     | Same as POSIX based implementation, with additional QNX      |
|          |                            |                 |          | specific build settings. Supports QNX 7.1 and 8.0.           |
+----------+----------------------------+-----------------+----------+--------------------------------------------------------------+
| windows  | STD                        | |ok|            | |na|     | Same as POSIX based implementation, but doesn't include      |
|          +----------------------------+-----------------+----------+ support for interrupts/signals.                              |
|          | Qt                         | |ok|            | |na|     |                                                              |
+----------+----------------------------+-----------------+----------+--------------------------------------------------------------+
| arduino  | Arduino                    | |na|            | |ok|     | Arduino doesn't provide any multi-process or multi-threading |
|          |                            |                 |          | support. So abstraction layer for this platform merely       |
|          |                            |                 |          | provides an empty stub for a common logic to compile. All    |
|          |                            |                 |          | dispatching and callbacks execution is done sequentially and |
|          |                            |                 |          | no synchronization is required.                              |
+----------+----------------------------+-----------------+----------+--------------------------------------------------------------+
| freertos | FreeRTOS                   | |ok|            | |ok|     | Even  though FreeRTOS comes with a basic implementation of   |
|          |                            |                 |          | std library, it lacks threads related functionality due to   |
|          |                            |                 |          | a bit different approach to concurrency (Tasks and           |
|          |                            |                 |          | Interrupts instead of threads).                              |
+----------+----------------------------+-----------------+----------+--------------------------------------------------------------+


Dispatchers Overview
======================

hsmcpp library is asynchronous by design. All transitions within it are
handled through events queue. To make things asynchronous, processing of
this queue must be done on a separate thread or some kind of event loop.
Since requirements to such processing mechanism will be different from
project to project, it was decided to make it an additional abstraction
(:hsmcpp:`IHsmEventDispatcher`) which could be replaced based on your specific
needs.

:hsmcpp:`IHsmEventDispatcher` responsibilities include:

-  asynchronously invoke listeners' callbacks after an event is
   emitted;
-  provide thread-safe way to emit events;
-  provide interrupts-safe way to emit events;
-  start/stop/restart timers;
-  maintain a list of listeners.

When initializing HSM object (see :hsmcpp:`HierarchicalStateMachine::initialize`) it's required to provide an instance of
:hsmcpp:`IHsmEventDispatcher`. Unless you keep a copy of shared_ptr with
dispatcher instance, it will be destroyed automatically during HSM
object destruction. Clients can use one of the built-in dispatchers or
implement their own.

.. _platforms-dispatchcher-methods:

Dispatcher Methods
-------------------

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Method
     - Behavior
   * - ``start()``
     - Called by the HSM during ``initialize()``. Never blocks. Arms the dispatcher so it accepts and queues
       events and begins processing them in the way defined by its driver (starts a thread, attaches to
       the host loop, or does nothing more for caller-driven dispatchers). Calling it when the dispatcher
       is already armed returns ``true``.
   * - ``run()``
     - Blocks until ``stop()`` is called. In ``DispatchMode::Blocking`` it runs the events loop in the
       calling thread. In ``DispatchMode::Async`` it only waits for the dispatcher's own thread to finish
       (replaces ``join()``).
   * - ``dispatchEvents()``
     - Processes the events that are currently pending and returns. The application is responsible for
       calling it periodically.
   * - ``stop()``
     - Stops event processing. See the rules below.

.. _platforms-dispatching-modes:

Dispatching Modes
-----------------

Dispatchers differ in who owns the thread that processes the events queue (the *driver*):

.. list-table::
   :header-rows: 1
   :widths: 18 82

   * - Driver
     - Behavior
   * - Threaded
     - The dispatcher creates its own thread (or RTOS task) and processes events on it.
   * - Hosted
     - Events are processed by an event loop that already exists in the application (GLib, Qt).
   * - Caller-driven
     - Events are processed in the application's own thread, either by a blocking ``run()`` call or by
       periodic calls to ``dispatchEvents()``.



Dispatchers that can be driven either by their own thread or by the caller take a ``DispatchMode``
argument in the constructor:

.. code-block::  c++

   enum class DispatchMode {
       Async,     // default: dispatcher creates its own thread
       Blocking   // events are processed inside run(), in the caller's thread
   };

   static std::shared_ptr<HsmEventDispatcherSTD> create(DispatchMode mode = DispatchMode::Async,
                                                        const size_t eventsCacheSize = DISPATCHER_DEFAULT_EVENTS_CACHESIZE);

The mode can't be changed after construction. Application code is the same for both modes:

.. code-block::  c++

   auto dispatcher = HsmEventDispatcherSTD::create(DispatchMode::Blocking);

   hsm.initialize(dispatcher);
   dispatcher->run();

Rules:

- Selecting a dispatcher that is not supported by the chosen platform (see `Supported Platforms`_) is a
  configuration error and fails during CMake configuration.
- ``stop()`` is always safe to call from any thread and from within a callback. If the dispatcher is not
  running, it does nothing. It can be called in two modes:

  - *non-blocking*: requests a stop and returns immediately;
  - *blocking*: returns only after event processing has actually stopped.

- ``run()`` can be called again after a stop. It restarts dispatching if the dispatcher is not already running.
  Calling ``run()`` while another ``run()`` is active returns ``false``.
- ``run()`` is supported only by some dispatchers (see the dispatchers table above). Dispatchers that are *hosted* by an
  external event loop (GLib, Glibmm, Qt) don't provide it, because the loop is owned by the framework.

HSM behavior depending on ``DispatchMode``:

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - 
     - ``DispatchMode::Async`` (default)
     - ``DispatchMode::Blocking``
   * - Thread that processes events
     - Thread (or task) created by the dispatcher.
     - Thread that called ``run()``.
   * - Thread that executes HSM callbacks
     - Thread created by the dispatcher.
     - Thread that called ``run()``.
   * - Callbacks start executing
     - Right after ``hsm.initialize()``. This includes the entry action of the initial state.
     - Only after ``run()`` is called. Events emitted before that are queued.
   * - ``run()``
     - Waits for the dispatcher's thread to finish (until ``stop()`` is called). Doesn't process events itself.
     - Processes events until ``stop()`` is called.
   * - Application thread after ``hsm.initialize()``
     - Free to continue. Calling ``run()`` is optional and only needed to keep the thread alive.
     - Must call ``run()``, otherwise no events are processed. ``run()`` doesn't return until ``stop()``,
       so further application logic has to be driven from HSM callbacks or other threads.

.. warning:: A synchronous transition waits until the event is processed. Because of that, it must never be
             requested from the thread that processes events (see the table above). The same applies to
             any other blocking call that waits for HSM to process an event. This restriction is not specific to
             ``DispatchMode``: for hosted dispatchers (GLib, Glibmm, Qt) it applies to the thread running the
             host event loop, and for ``dispatchEvents()`` based dispatchers to the thread that calls it.



.. _platforms-builtin-dispatchers:

Built-in Dispatchers
====================

Currently hsmcpp includes the following dispatchers (all of them are derived from :hsmcpp:`HsmEventDispatcherBase`):

The *Threaded*, *Hosted* and *Caller-driven* columns show which driver each dispatcher supports
(see :ref:`platforms-dispatching-modes`). Unsupported combinations are rejected during CMake configuration.

+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+
| Dispatcher                                | Modes                                                    | Create / Init / Delete | Details                                            |
|                                           +----------+--------+---------------+----------------------+                        |                                                    |
|                                           | Threaded | Hosted | Caller-driven | Caller-driven        |                        |                                                    |
|                                           |          |        | ``run()``     | ``dispatchEvents()`` |                        |                                                    |
+===========================================+==========+========+===============+======================+========================+====================================================+
| :hsmcpp:`HsmEventDispatcherSTD`           | |ok|     | |na|   | |ok|          | |na|                 | anywhere               | Uses std::thread to dispatch HSM events.           |
+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+
| :hsmcpp:`HsmEventDispatcherFreeRTOS`      | |ok|     | |na|   | |ok|          | |na|                 | FreeRTOS Task          | Uses a FreeRTOS task to dispatch HSM events.       |
+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+
| :hsmcpp:`HsmEventDispatcherGLib`          | |na|     | |ok|   | |na|          | |na|                 | event loop             | Dispatches hsm events through Glib main loop.      |
+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+
| :hsmcpp:`HsmEventDispatcherGLibmm`        | |na|     | |ok|   | |na|          | |na|                 | event loop             | Same as HsmEventDispatcherGLib, but uses Glibmm    |
|                                           |          |        |               |                      |                        | (C++ wrapper over Glib) and Glib::Dispatcher to    |
|                                           |          |        |               |                      |                        | handle events.                                     |
+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+
| :hsmcpp:`HsmEventDispatcherQt`            | |na|     | |ok|   | |na|          | |na|                 | event loop             | Dispatches hsm events through main Qt event loop.  |
+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+
| :hsmcpp:`HsmEventDispatcherSingleThread`  | |na|     | |na|   | |ok|          | |ok|                 | anywhere               | Dispatches hsm events in the application's thread, |
|                                           |          |        |               |                      |                        | either inside run() or every time dispatchEvents() |
|                                           |          |        |               |                      |                        | is called.                                         |
+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+
| :hsmcpp:`HsmEventDispatcherArduino`       | |na|     | |na|   | |na|          | |ok|                 | anywhere               | Dispatches hsm events every time dispatchEvents()  |
|                                           |          |        |               |                      |                        | method is called in Arduino's loop() function.     |
+-------------------------------------------+----------+--------+---------------+----------------------+------------------------+----------------------------------------------------+

Since these dispatchers have dependencies on external libraries (and only
one of them is usually needed) you need to explicitly enable them for
compilation using these CMake options:

- HSMBUILD_DISPATCHER_GLIB
- HSMBUILD_DISPATCHER_GLIBMM
- HSMBUILD_DISPATCHER_STD
- HSMBUILD_DISPATCHER_QT
- HSMBUILD_DISPATCHER_FREERTOS

.. _platforms-dispatcher-std:

HsmEventDispatcherSTD
---------------------

See :hsmcpp:`HsmEventDispatcherSTD`. It is a simple thread based dispatcher. Internally it
uses std::thread to start a new thread.

Simplified logic:

.. uml:: ./dispatchers_std.pu
   :align: center
   :alt: Simplified events dispatcher logic

This dispatcher is compatible with all types of applications and should
not interfere with existing event loops from other frameworks. If
desirable it's also possible to use HsmEventDispatcherSTD as a
replacement of your application main loop. To do so you need to call
:hsmcpp:`HsmEventDispatcherSTD::run` (previously ``join()``) to prevent main thread from exiting. For
reference see :repo-link:`/examples/00_helloworld/00_helloworld_std.cpp`.

.. _platforms-dispatcher-glib:

HsmEventDispatcherGlib
----------------------

See :hsmcpp:`HsmEventDispatcherGLib`. It utilizes GLib main loop and pipe to dispatch
events. Clients can specify which GLib context to use (if application
has multiple) by providing GMainContext to constructor:

.. code-block::  c++

   explicit HsmEventDispatcherGLib(GMainContext* context);

To use default GLib main loop just use default constructor:

.. code-block::  c++

   HsmEventDispatcherGLib();

.. _platforms-dispatcher-glibmm:

HsmEventDispatcherGlibmm
------------------------

See :hsmcpp:`HsmEventDispatcherGLibmm`. In general is same as :hsmcpp:`HsmEventDispatcherGLib`, but it utilizes
GLib::Dispatcher class to handle events. Due to GLib::Dispatcher
implementation this applies some restrictions:

-  HsmEventDispatcherGLibmm must be constructed and destroyed in the
   receiver thread (the thread in whose main loop it will execute its
   connected slots)
-  registerEventHandler() must be called from the same thread where
   dispatcher was created.

For more details see: `Using
Glib::Dispatcher <https://developer.gnome.org/gtkmm-tutorial/stable/sec-using-glib-dispatcher.html.en>`__

Not following these rules will result in an occasional SIGSEGV crash
(usually when deleting dispatcher instance).

Unless you really have to, it's **always better to reuse a single
dispatcher instance for multiple HSMs** instead of creating/deleting
multiple ones (they will anyway handle events sequentially since they use
the same Glib main loop).


.. _platforms-dispatcher-qt:

HsmEventDispatcherQt
--------------------

See :hsmcpp:`HsmEventDispatcherQt`. It utilizes QCoreApplication::postEvent() function for
posting events on Qt's main event loop. As a result all HSM callbacks
are executed on the same thread where event loop is running (usually
main thread).


.. _platforms-dispatcher-arduino:

HsmEventDispatcherArduino
-------------------------

See :hsmcpp:`HsmEventDispatcherArduino`. Dispatching is done by periodically calling dispatchEvents() in the Arduino's loop() function. All transitions and callbacks
are processed within it. Therefore it's advised to avoid using blocking operations inside HSM callbacks
to make your software more responsive. Instead, utilization of async APIs is highly recommended.
When possible, try replacing calls to delay() with HSM timeouts.

.. note:: It's advised to allocate instances of dispatcher and HSM on heap.

Compiling
~~~~~~~~~

Arduino build is not supported in current CMake configuration. Recommended way of including hsmcpp
for Arduino software is by using `PlatformIO IDE <https://platformio.org/platformio-ide>`__
and `PlatformIO package <https://registry.platformio.org/libraries/igor-krechetov/hsmcpp>`__.


.. _platforms-dispatcher-freertos:

HsmEventDispatcherFreeRTOS
--------------------------

See :hsmcpp:`HsmEventDispatcherFreeRTOS`. It utilizes a custom FreeRTOS Task to handle HSM events and callbacks.
Task is created and started during the call to the dispatcher's initialize() API.

.. note:: Creation and initialization of HSM and dispatcher should  be done inside of a Task and not main() function.


Compiling
~~~~~~~~~

hsmcpp library must be compiled as part of your application's build. Make sure to set **HSMBUILD_FREERTOS_ROOT**
build option and specify path to your FreeRTOS root directory.
For reference see :repo-link:`/examples/08_freertos`


FreeRTOS configuration file
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Due to the specifics of the platform, you would usually need a FreeRTOS configuration file.
If you don't care much about specific settings, hsmcpp library already includes a default
configuration (though I do recommend to review it to avoid any unexpected behavior of your code).
In case a custom configuration is needed, it can be specified using **HSMBUILD_FREERTOS_CONFIG_FILE_DIRECTORY**
build option. It should point to a folder containing your `FreeRTOSConfig.h <https://www.freertos.org/a00110.html>`__ file.

.. warning:: FreeRTOSConfig.h included in hsmcpp repository was tested only with POSIX simulation of FreeRTOS. It should be
             treated only as a reference and it's your responsibility to provide correct config for your specific HW.

Additionally, following FreeRTOS features must be enabled:

- INCLUDE_xTaskGetCurrentTaskHandle = 1
- configUSE_TASK_NOTIFICATIONS = 1
- configUSE_TIMERS = 1
- configUSE_MUTEXES = 1
- configSUPPORT_DYNAMIC_ALLOCATION = 1

If you are using interrupts (ISR) in your code, you must provide implementation for
xPortIsInsideInterrupt() API (usually provided by your FreeRTOS port; defined in portmacro.h). In case this
API is not available and you are not going to interact with HSM from within an interrupt
handler, then you can enable default implementation of xPortIsInsideInterrupt() by turning
on **BUILD_FREERTOS_DEFAULT_ISR_DETECT** build option (default implementation simply always returns **FALSE**).

.. warning:: Using this option will make most calls to hsmcpp API from ISR unsafe and will result in undefined behavior (most often memory corruption and crash).



Implementing custom dispatchers
===============================

Even though STD based dispatcher will work in all situations, sometimes
it's not desirable or even impossible to have an additional unmanaged
thread running in the process (for example in case of RTOS systems which
often utilize watchdog mechanism). In this case it's possible to use
your own dispatcher by implementing the :hsmcpp:`IHsmEventDispatcher` interface.
When doing so, keep the following things in mind:

-  emit() method should be thread-safe.
-  start() method is used by HSM to start event dispatching. It is
   called during initialize() and must be non blocking. Calling this
   method when dispatching is already ongoing should always return TRUE.
-  registerEventHandler must support multiple callbacks registration.
   This is needed to support sharing dispatcher between different HSM
   instances.

Even though you can implement :hsmcpp:`IHsmEventDispatcher` interface
directly, it's recommended to use :hsmcpp:`HsmEventDispatcherBase` as your
parent class.

I recommend checking existing dispatchers as a reference to get an idea
on how to implement your own:

-  :repo-link:`/src/HsmEventDispatcherGLib.cpp`
-  :repo-link:`/src/HsmEventDispatcherGLibmm.cpp`
-  :repo-link:`/src/HsmEventDispatcherSTD.cpp`
-  :repo-link:`/src/HsmEventDispatcherQt.cpp`
-  :repo-link:`/src/HsmEventDispatcherArduino.cpp`
-  :repo-link:`/src/HsmEventDispatcherFreeRTOS.cpp`

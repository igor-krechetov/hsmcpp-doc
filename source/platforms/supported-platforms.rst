.. _platforms-supported:

##################################
Supported Platforms
##################################

.. contents::
   :local:


.. |ok| replace:: |:white_check_mark:|
.. |na| replace:: |:x:|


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


.. _memory:

##################################
Memory Footprint
##################################

Memory cost of hsmcpp, reported separately for each platform. Numbers from different
platforms are not comparable: they use different compilers, standard libraries,
word sizes and measurement methods.

.. list-table::
   :header-rows: 1
   :widths: auto

   * - Platform
     - Measured
     - Method
   * - :ref:`Arduino (ESP8266, NodeMCU v3) <memory-arduino>`
     - 2026-12-30, hsmcpp 1.2.3
     - real hardware, flash/RAM from the linker, heap from ``ESP.getFreeHeap()``
   * - :ref:`Linux (x86-64, STD dispatcher) <memory-linux>`
     - 2026-12-30, hsmcpp 1.2.3 + unreleased
     - ``tests/memory/memory_benchmark``, requested heap bytes

.. toctree::
   :maxdepth: 2

   memory-arduino
   memory-linux

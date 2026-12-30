.. _memory-linux:

##################################
Memory: Linux
##################################

.. contents::
   :local:

Heap usage of hsmcpp with the STD dispatcher, measured on 2026-12-30 with
``tests/memory/memory_benchmark``. The full output is in
``linux/memory_benchmark_2026-12-30.txt``.

Setup
=====

.. list-table::
   :header-rows: 0
   :widths: auto

   * - OS
     - Ubuntu 22.04.5 LTS, kernel 6.8.0-163-generic, x86-64
   * - Compiler
     - g++ 11.4.0, libstdc++
   * - Build
     - ``just build`` (CMake build type Debug, ``-DCMAKE_CXX_STANDARD=11``), default options
   * - Dispatcher
     - ``HsmEventDispatcherSTD`` (own thread)
   * - hsmcpp
     - 1.2.3 plus the unreleased ``tests/memory`` benchmark (branch ``doc/memory-report``)
   * - Command
     - ``build/tests/memory/memory_benchmark`` (the ``just memory`` recipe runs the same binary with ``--check tests/memory/baseline.txt``)

**Method.** ``AllocTracker.cpp`` replaces the global ``operator new/delete`` and counts the
bytes the program *requests*. This covers all threads, including the dispatcher thread,
ignores allocator rounding and fragmentation, and is deterministic. Values are heap bytes
on a 64-bit build. Flash/binary size was not measured in this run (see
``binary_footprint.txt`` for an older, separate measurement).

Summary
=======

.. list-table::
   :header-rows: 1
   :widths: auto

   * -
     - Heap
   * - Dispatcher (``HsmEventDispatcherSTD``)
     - 728 B
   * - Empty state machine object
     - 1,104 B
   * - ``initialize()`` of a flat machine (enters the initial state)
     - 320 B
   * - State + its transition (registered, no callbacks)
     - 264 B
   * - State + its transition, with 3 state callbacks and 1 transition callback
     - 424 B
   * - One simple transition at runtime (``A -> B``)
     - 992 B requested in 21 allocations, 0 B retained
   * - Heap growth while running
     - 0 B (``steady_growth_bytes=0``)
   * - Leaks after destroying the machine and dispatcher
     - 0 B in all scenarios

The fixed cost of dispatcher plus empty machine is 1,832 B.

Derived from the size table below (not measured separately): a state costs about 136 B and
each transition about 128 B, assuming all transitions cost the same. A machine with
100 states and 200 transitions needs 41,352 B in total.

Size of a flat machine
======================

N states, 2N transitions (ring forward and backward). ``total_B`` includes the fixed cost,
which is why small machines have a high cost per state.

No callbacks:

.. list-table::
   :header-rows: 1
   :widths: auto

   * - States
     - Transitions
     - reg_bytes
     - allocs
     - init_B
     - total_B
     - peak_B
     - B/state
   * - 3
     - 6
     - 1,176
     - 9
     - 320
     - 3,328
     - 4,016
     - 1,109
   * - 10
     - 20
     - 3,920
     - 30
     - 320
     - 6,072
     - 6,760
     - 607
   * - 50
     - 100
     - 19,600
     - 150
     - 320
     - 21,752
     - 22,440
     - 435
   * - 100
     - 200
     - 39,200
     - 300
     - 320
     - 41,352
     - 42,040
     - 413

With 3 state callbacks and 1 transition callback per state (32 B captures):

.. list-table::
   :header-rows: 1
   :widths: auto

   * - States
     - Transitions
     - reg_bytes
     - allocs
     - init_B
     - total_B
     - peak_B
     - B/state
   * - 3
     - 6
     - 1,656
     - 24
     - 320
     - 3,808
     - 4,528
     - 1,269
   * - 10
     - 20
     - 5,520
     - 80
     - 320
     - 7,672
     - 8,392
     - 767
   * - 50
     - 100
     - 27,600
     - 400
     - 320
     - 29,752
     - 30,472
     - 595
   * - 100
     - 200
     - 55,200
     - 800
     - 320
     - 57,352
     - 58,072
     - 573

Columns: ``reg_bytes`` is the cost of the ``registerState/Transition/...`` calls, ``allocs`` the
number of allocations they make, ``init_B`` the cost of ``initialize()``, ``peak_B`` the maximum
live bytes during the scenario.

Scenarios
=========

Per-unit values are calculated from the two largest sizes of each scenario.

.. list-table::
   :header-rows: 1
   :widths: auto

   * - Scenario
     - Sizes (n)
     - Per unit, registration
     - Per unit, initialize
     - Per unit, first execution
     - Peak at largest n
   * - ``flat_ring`` (1 state + 1 transition per unit)
     - 10, 100, 1000
     - 264 B
     - 0 B
     - 0 B
     - 266,840 B (n=1000)
   * - ``flat_ring_callbacks``
     - 10, 100, 1000
     - 424 B
     - 0 B
     - 0 B
     - 426,904 B (n=1000)
   * - ``hierarchy_chain`` (nested composite states)
     - 20, 50, 100
     - 264 B
     - 24 B
     - 0 B
     - 35,712 B (n=100)
   * - ``parallel_fanout`` (parallel regions)
     - 10, 50, 100
     - 264 B
     - 0 B
     - 24 B
     - 48,304 B (n=100)
   * - ``history_groups``
     - 10, 50, 100
     - 848 B
     - 0 B
     - 0 B
     - 87,760 B (n=100)

Runtime scenarios (steady state, no growth, ``leak_bytes=0``):

.. list-table::
   :header-rows: 1
   :widths: auto

   * - Scenario
     - Allocations per 1000 transitions
     - Heap growth
   * - ``runtime_steady``
     - 21,000
     - 0 B
   * - ``runtime_payload`` (transition with a payload)
     - 28,000
     - 0 B

Cost of one operation
=====================

Steady state, average of 20 runs, dispatcher thread included.

.. list-table::
   :header-rows: 1
   :widths: auto

   * - Operation
     - Allocations
     - Requested
     - Retained
     - Peak
   * - simple transition ``A -> B``
     - 21
     - 992 B
     - 0 B
     - 688 B
   * - simple transition ``B -> A``
     - 21
     - 992 B
     - 0 B
     - 688 B
   * - into composite ``A -> P`` (enters substate ``C1``)
     - 35
     - 1,632 B
     - 24 B
     - 856 B
   * - out of composite ``P/C1 -> A``
     - 26
     - 1,112 B
     - -24 B
     - 784 B
   * - cancelled, from composite (``X`` rejects entry)
     - 22
     - 944 B
     - 0 B
     - 680 B
   * - cancelled, from composite (``R`` rejects entry)
     - 22
     - 944 B
     - 0 B
     - 680 B
   * - cancelled, into composite (entry child rejects)
     - 33
     - 1,584 B
     - 0 B
     - 856 B

The active state stayed ``C1`` after both cancelled transitions.

Baseline check
==============

``just memory`` compares the run with ``tests/memory/baseline.txt`` and **failed** on this
build: 8 values grew beyond the tolerance (2% + 32 B, ``peak_bytes`` +512 B). The baseline
was recorded on a branch based on 1.1.1 (the 1.2.x releases came later) and was not updated.

.. list-table::
   :header-rows: 1
   :widths: auto

   * - Value
     - Baseline
     - Now
   * - ``runtime_steady.{10,100}.allocs_per_1000_transitions``
     - 15,000
     - 21,000
   * - ``runtime_payload.{10,100}.allocs_per_1000_transitions``
     - 22,000
     - 28,000
   * - ``parallel_fanout.{10,50,100}.peak_bytes``
     - 6,552 / 22,232 / 41,832
     - 7,264 / 25,504 / 48,304
   * - ``runtime_payload.10.peak_bytes``
     - 5,654
     - 6,491

Registration, initialization and leak values match the baseline. The cause of the extra
allocations per transition was not investigated.

Reproducing
===========

.. code-block:: bash

   just build
   build/tests/memory/memory_benchmark          # print the results
   just memory                                  # compare with tests/memory/baseline.txt

See ``tests/memory/README.md`` for the metric definitions.


.. _features-advanced-cancellation:

##################################
Transition Cancellation
##################################

.. contents::
   :local:

Overview
--------

A transition can be stopped in three places:

-  **condition** (guard) of the transition, see :ref:`features-transitions`;
-  **exiting** callback of a state which is being exited;
-  **entering** callback of a state which is being entered.

Both state callbacks cancel the transition by returning **false** (see :ref:`features-states`).
All three mechanisms are deterministic, but they are evaluated at different moments of the
transition and lead to different results. This chapter explains these differences and the
corner cases of cancellation, so that you can decide where to place each check and how your
application should handle a rejected transition.

Callbacks of a transition are executed in the following order:

#. condition of the transition;
#. exiting callbacks of all exited states (descendants before ancestors);
#. transition callback;
#. entering callbacks of all entered states (ancestors before descendants);
#. state changed callbacks.

.. list-table::
   :header-rows: 1
   :widths: 16 28 28 28

   * -
     - Condition
     - Exiting callback
     - Entering callback
   * - Belongs to
     - one transition
     - the exited state (applies to every transition which exits it)
     - the entered state (applies to every transition which enters it)
   * - Executed after
     - nothing
     - exiting callbacks of active descendants
     - exiting callbacks, transition callback
   * - Has access to transition arguments
     - yes
     - no
     - yes
   * - Considered by :hsmcpp:`HierarchicalStateMachine::isTransitionPossible`
     - yes
     - no
     - no
   * - When it rejects
     - transition is not executed at all
     - source state stays active
     - source state is restored by re-entering it

.. note:: The library does not undo side effects of callbacks which were already executed before
          the cancellation. Only the set of active states is restored.


Error handling
--------------

The library guarantees that cancellation always leaves the state machine in a defined
configuration. What the application does after a rejected transition is part of the application
design:

-  The outcome of an event is reported once, after all transitions triggered by it were processed
   (including entry points and history restoration of composite targets).
-  The event fails if no transition was executed, or if **at least one** of its transitions was
   cancelled, even when other transitions completed. In this case
   :hsmcpp:`HierarchicalStateMachine::transitionSync` returns **false** and the callback registered
   with :hsmcpp:`HierarchicalStateMachine::registerFailedTransitionCallback` is called once.
   The resulting configuration is still defined by the cancellation rules of this chapter, so after a failure the
   application can inspect the active states to see which transitions completed.
-  The failed transition callback receives a :hsmcpp:`TransitionFailureReason`:

   .. list-table::
      :header-rows: 1
      :widths: 30 70

      * - Reason
        - Meaning
      * - ``CANCELED_BY_EXIT``
        - at least one transition was cancelled by an exiting callback
      * - ``CANCELED_BY_ENTRY``
        - at least one transition was cancelled by an entering callback
      * - ``CONDITION_FAILED``
        - transitions are registered for the event, but all their conditions are false
      * - ``NO_TRANSITION``
        - no transition is registered for the event in any of the active states

   When several transitions of one event fail for different reasons, the reason listed higher in
   the table is reported.

   .. code-block:: c++

      hsm.registerFailedTransitionCallback([](const std::list<hsmcpp::StateID_t>& activeStates,
                                              const hsmcpp::EventID_t event,
                                              const hsmcpp::VariantVector_t& args,
                                              const hsmcpp::TransitionFailureReason reason) {
          if (hsmcpp::TransitionFailureReason::CANCELED_BY_ENTRY == reason) {
              // e.g. retry later or switch to an error state
          }
      });
-  If a failure needs dedicated handling (retry with a limit, error reporting, fallback mode),
   model it explicitly: let the state accept the transition and send an event to an error state
   instead of rejecting it in the entering callback. This keeps the error handling visible in the
   state machine structure.


.. _features-advanced-entering:

Entering callback vs Transition Guard
-------------------------------------

Logically, a check in the entering callback is similar to a condition: in both cases the transition
does not reach its target state. The difference is when the check is made (see the order of
callbacks in the overview) and what happens to the source state when other transitions are
triggered by the same event.

.. uml:: ./cancellation_guard_vs_entry.pu
   :align: center
   :alt: Condition compared to entering callback

In both examples **A** has two transitions for **E1** and the transition to **B** is rejected.
Highlighted states are active after **E1**:

-  **Condition is false.** Transition to **B** is not executed at all. **A** is left by the
   transition to **C**. Active states: **C**.
-  **Entering callback of B returns false.** Transition to **B** was already started and
   **A** was already exited, so **A** is restored. Transition to **C** completes
   independently. Active states: **A**, **C**.

In the second case, the rejected transition stays pending at its source. If the application sends
**E1** again and **B** accepts it this time, the state machine ends up in **B**, **C**. **C** is
already active, so it is not entered again.

When the entering callback returns **false**:

-  the remaining callbacks of the transition are not executed;
-  the target state doesn't become active;
-  the exited source states are re-entered (entering and state changed callbacks are executed).
   Their entering callbacks can't cancel the re-entry, otherwise the state machine could end up
   without any active state or in an endless loop.

Because the source is re-entered, its entering callback can be executed more than once without
the state being exited in between from the application's point of view. Entering callbacks of
states which can be restored this way must tolerate repeated execution.

Before and after
~~~~~~~~~~~~~~~~

Consider a device which, on **START**, begins logging and also tries to start the heater. The heater
must not be started when the power supply is not OK.

**Before:** the check is placed in the entering callback of **Heating**. The checked
actions are highlighted in red.

.. uml:: ./cancellation_entry_before.pu
   :align: center
   :alt: Check in the entering callback

.. code-block:: c++
   :emphasize-lines: 4-6

   hsm.registerState(DeviceState::Idle);
   hsm.registerState(DeviceState::Logging);
   hsm.registerState(DeviceState::Heating, nullptr,
                     [](const hsmcpp::VariantVector_t& args) {
                         return isSupplyOk();   // false: reject the transition
                     });
   hsm.registerTransition(DeviceState::Idle, DeviceState::Heating, DeviceEvent::START);
   hsm.registerTransition(DeviceState::Idle, DeviceState::Logging, DeviceEvent::START);

The transition to **Heating** is rejected only after it was started. **Idle** is restored, so it stays
active next to **Logging** and the device is not in the state which the application expected.

**After:** the same check is moved to the condition of the transition.

.. uml:: ./cancellation_entry_after.pu
   :align: center
   :alt: Check in the condition

.. code-block:: c++
   :emphasize-lines: 5-6

   hsm.registerState(DeviceState::Idle);
   hsm.registerState(DeviceState::Logging);
   hsm.registerState(DeviceState::Heating);
   hsm.registerTransition(DeviceState::Idle, DeviceState::Heating, DeviceEvent::START,
                          nullptr,
                          [](const hsmcpp::VariantVector_t& args) { return isSupplyOk(); },
                          true);
   hsm.registerTransition(DeviceState::Idle, DeviceState::Logging, DeviceEvent::START);

The transition to **Heating** is not started at all, **Idle** is left by the transition to **Logging**
and only **Logging** is active.

Choosing the placement
~~~~~~~~~~~~~~~~~~~~~~

You choose between the two behaviors by placing the check:

-  use a **condition** when a rejected transition should simply not happen;
-  use the **entering callback** when the transition should stay pending and could be retried.

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * -
     - Entering callback
     - Transition guard
   * - Owner
     - the entered state (applies to every incoming transition)
     - one transition
   * - Evaluated
     - after the source is exited and the transition callback is executed
     - before anything is exited
   * - Pros
     - - one check for all incoming transitions, including implicit ones (entry points, history, final states)
       - can perform the action (open device, lock resource) and report its failure
       - can use the results of exiting and transition callbacks
       - receives the event arguments
     - - nothing is exited or restored when it is false
       - no side effects: it only answers "may this transition happen?"
       - considered by :hsmcpp:`HierarchicalStateMachine::isTransitionPossible`
       - the other transitions of the event are not influenced by the rejected one
   * - Cons
     - - the source is exited and restored, so its callbacks run twice
       - the source stays active together with the targets of the other transitions of the event
       - side effects of callbacks which were already executed are not undone
       - not considered by ``isTransitionPossible()``
     - - has to be repeated on every transition which needs it
       - can't be used for implicit transitions which have no application condition
       - can only predict whether an operation will succeed
   * - Fits better when
     - entering means acquiring something which can fail, or the check must apply to every way of
       entering the state
     - the transition simply must not happen, the check is cheap and has no side effects

**Example: try-acquire on entry.** The entering callback does the work and rejects the transition
if it fails. A guard could only guess whether ``open()`` would succeed:

.. code-block:: c++
   :emphasize-lines: 3-5

   hsm.registerState(DeviceState::Connected,
                     nullptr,
                     [&](const hsmcpp::VariantVector_t& args) {
                         return connection.open();   // false: stay in the source state
                     });

The "After" example above shows the opposite case: a precondition of a single transition which
must be ignored without any other effect is best expressed as a guard.

The two placements can be combined: a guard filters out the cases which are known to be impossible
in advance and the entering callback handles the failures which are only discovered while entering.


.. _features-advanced-exiting:

Exiting callback vs Transition Guard
------------------------------------

Returning **false** from the exiting callback keeps the state active. Since the callback belongs to
the state, it protects the state from every transition which would exit it, including transitions
registered for its parent states. The parent doesn't need to know about it.

.. uml:: ./cancellation_exit_substate.pu
   :align: center
   :alt: Substate blocks a transition of its parent

In this example **Flashing** rejects the **POWER_OFF** transition of **Device** while a write is in
progress, so **Device** doesn't need a condition which checks its own substates.

A transition guard (condition) is evaluated before any state is exited, see
:ref:`features-advanced-entering` and :ref:`features-transitions`. Both mechanisms can stop a transition, but they are owned by different
elements:

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * -
     - Exiting callback
     - Transition guard
   * - Owner
     - the state which is being exited
     - one transition
   * - Pros
     - - protects the state from **every** transition which exits it, including transitions of parent states
       - parent states don't need to know about the substates' internal rules
       - one check instead of a copy on each outgoing transition
     - - has access to the event arguments
       - can depend on the event: the same state can be left on one event and not on another
       - evaluated before anything is exited, so no state has to be restored
       - considered by :hsmcpp:`HierarchicalStateMachine::isTransitionPossible`
   * - Cons
     - - doesn't receive the event or its arguments
       - if the state has active descendants, they are already exited and have to be re-entered on rejection
       - can't be queried with ``isTransitionPossible()``
     - - must be repeated on every transition which needs the check
       - can't protect against transitions registered by someone else
   * - Fits better when
     - the state must not be left because of its own internal condition (write in progress,
       critical section, resource in use), whatever the event is
     - the decision depends on the event, its arguments or on the transition target

**Example: the state protects itself.** Flashing can't be interrupted by any transition, now or
in the future. The rule lives next to the state:

.. code-block:: c++
   :emphasize-lines: 4

   hsm.registerState(DeviceState::Flashing,
                     nullptr,                 // state changed
                     nullptr,                 // entering
                     []() { return !isWriteInProgress(); });  // exiting

**Example: the rule depends on the event.** ``POWER_OFF`` must wait for the write, but ``RESET`` is
allowed to abort it. An exiting callback can't distinguish them, so the rule is placed in the
guard of the one transition which needs it:

.. code-block:: c++
   :emphasize-lines: 4-5

   hsm.registerTransition(DeviceState::Device,
                          DeviceState::Off,
                          DeviceEvent::POWER_OFF,
                          nullptr,
                          [](const hsmcpp::VariantVector_t& args) { return !isWriteInProgress(); },
                          true);
   hsm.registerTransition(DeviceState::Device, DeviceState::Booting, DeviceEvent::RESET);

Keep in mind:

-  The exiting callback doesn't receive the event or its arguments. It can only decide that the
   state can't be left right now, not that it can't be left on a specific event. Event-specific
   rules belong to conditions.
-  Rejection cancels the transitions of the current event which would exit this state.
   Transitions from other active states are not affected.
-  Active states are exited starting from descendants. If a state which still has active
   descendants rejects the transition, its descendants were already exited. They are re-entered
   in the same way as a rejected source state (see :ref:`features-advanced-entering`).

.. tip:: Put rejecting exiting callbacks on states which don't have substates. Then no state is
         exited before the rejection and nothing has to be re-entered.


Composite states and history
----------------------------

Entering a composite state is a single transition, even though its substates are activated in
several steps (parent, entry points, substates of each entry point, history targets). If any state
entered by this transition rejects it, the **whole** transition is cancelled:

-  all states activated by the transition are exited (their exiting callbacks are executed and
   can't cancel the rollback);
-  a history record used by the transition is kept, so the next transition to the history state
   can restore it;
-  the source state is restored.

A composite state never stays active with only part of its substates.

.. uml:: ./cancellation_composite.pu
   :align: center
   :alt: Cancellation inside a composite state

In this example **P** has two entry points (**A** and **B**), which form two parallel regions.
**B** rejects the transition, so **P** and **A** are exited again and **S** stays the only active
state. The same applies when the rejecting state is deeper in the hierarchy, or when it is the
target of a history state.

Before and after: entering a composite state
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Before E1.** Only **S** is active:

.. uml:: ./cancellation_composite_before.pu
   :align: center
   :alt: Composite state, before the event

**After E1.** **A** was entered, but **B** rejected the transition:

.. uml:: ./cancellation_composite_after.pu
   :align: center
   :alt: Composite state, after the rejected transition

**After cancellation.** The whole transition is cancelled, **P** and **A** are exited and **S** is restored:

.. uml:: ./cancellation_composite_final.pu
   :align: center
   :alt: Composite state, after restoring

Before and after: history
~~~~~~~~~~~~~~~~~~~~~~~~~

A rejected transition doesn't consume the history record. **Before RESUME** the history of **P**
points to **Y** and **S** is active:

.. uml:: ./cancellation_history_before.pu
   :align: center
   :alt: History, before the event

**After RESUME** restoring **Y** was rejected by its entering callback. **S** is restored and the
history still points to **Y**, so the next **RESUME** restores it if **Y** accepts the entry:

.. uml:: ./cancellation_history_after.pu
   :align: center
   :alt: History, after the rejected restoration


Concurrent transitions
----------------------

When one event triggers several transitions, each transition is cancelled independently. A
transition is one registered transition together with everything it activates implicitly
(entry points, parallel regions, history). Cancelling one transition doesn't affect the others,
and the source state is restored by each cancelled transition.

.. uml:: ./cancellation_fanout.pu
   :align: center
   :alt: Several transitions triggered by one event

.. list-table:: Active states after **E1**
   :header-rows: 1
   :widths: 30 70

   * - Rejecting state
     - Active states
   * - **A**
     - **S**, **P2**, **B**, **C**, **D**
   * - **C**
     - **S**, **P1**, **A**, **D** (**P2** and **B** belong to the cancelled transition)
   * - **D**
     - **S**, **P1**, **A**, **P2**, **B**, **C**
   * - none
     - **P1**, **A**, **P2**, **B**, **C**, **D**

The result doesn't depend on the order in which transitions were registered.

The restored source is a fully active state. Be aware of the consequences:

-  All other transitions, timers and state actions of the source stay active together with the
   targets of the successful transitions. If the source and the targets are supposed to be
   sequential, they now run in parallel until the cancelled transition is retried successfully.
-  When the event is sent again, transitions to targets which are already active are executed
   again, but their targets are not entered again. The exiting callback of the source and the
   transition callbacks of these transitions are executed on every retry, so they must be safe
   to repeat.
-  The source stays active for as long as the rejecting state keeps rejecting the transition.

If this is not what you want, use a condition instead of rejecting the transition in the
entering callback.

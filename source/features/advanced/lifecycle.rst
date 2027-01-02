:orphan:

..
   TODO: placeholder, uncomment when the chapter is written
   and add it to the toctree in advanced.rst.

   .. _features-advanced-lifecycle:

   ##################################
   State Machine Lifecycle
   ##################################

   Initialization
   --------------

   -  initialize(), dispatcher ownership and lifetime.

   Top level final state
   ---------------------

   -  behavior after reaching a top level final state (link to :ref:`features-substates`
      Final State section instead of duplicating it).

   Release and destruction
   -----------------------

   -  release() and on which thread it must be called;
   -  destroying HSM with pending events or running timers.

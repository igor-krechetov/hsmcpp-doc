.. _platforms:

##################################
Platforms
##################################

Most of the hsmcpp library's functionality is platform independent. But implementation of events dispatching, timers and multi-threading support highly depends on underlying OS. To allow support of various execution environments platform and framework specific parts were separated into an abstraction layer.

.. toctree::
   :maxdepth: 2

   supported-platforms
   memory/memory
   dispatchers

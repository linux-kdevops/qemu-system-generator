.. SPDX-License-Identifier: copyleft-next-0.3.1

.. code-block:: console
   :class: cmd-host

   $ sudo apt install build-essential debhelper cargo scdoc
   $ dpkg-buildpackage --no-sign --build=binary
   $ sudo apt install ../qemu-system-generator_0.1.0_"$(dpkg --print-architecture)".deb

A user manager picks the generator up at its next ``daemon-reload`` or
login.

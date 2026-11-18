.. SPDX-License-Identifier: copyleft-next-0.3.1

============
Installation
============

.. code-block:: console
   :caption: host
   :class: cmd-host

   $ git clone https://github.com/linux-kdevops/qemu-system-generator
   $ cd qemu-system-generator

.. _install-user:

User package
============

The generator installs for your user under ``~/.local/``, where the UAPI
group's `Linux File System Hierarchy`_ puts a user package. First install
what the build and the machines' units need:

.. tab-set::
   :sync-group: distro

   .. tab-item:: Debian
      :sync: debian

      .. code-block:: console
         :class: cmd-host

         $ sudo apt install make cargo scdoc virtiofsd socat qemu-system-x86

      On arm64, ``qemu-system-arm`` in place of ``qemu-system-x86``.

   .. tab-item:: Fedora
      :sync: fedora

      .. code-block:: console
         :class: cmd-host

         $ sudo dnf install make cargo scdoc virtiofsd socat qemu-system-x86

      On arm64, ``qemu-system-aarch64`` in place of ``qemu-system-x86``.

   .. tab-item:: Ubuntu
      :sync: ubuntu

      Ubuntu 26.04 or later, for Rust 1.85:

      .. code-block:: console
         :class: cmd-host

         $ sudo apt install make cargo scdoc virtiofsd socat qemu-system-x86

      On arm64, ``qemu-system-arm`` in place of ``qemu-system-x86``.

   .. tab-item:: Nix
      :sync: nix

      Nix installs `QEMU`_, `virtiofsd`_ and :cmd:`socat` with the
      generator. Skip the ``make`` steps below:

      .. code-block:: console
         :class: cmd-host

         $ nix profile add .
         $ systemctl --user enable --now \
             ~/.nix-profile/lib/systemd/user/qemu-system-generator.service \
             ~/.nix-profile/lib/systemd/user/qemu-system-generator.path

      With `use-xdg-base-directories`_, the profile's link is
      ``~/.local/state/nix/profile``. To upgrade:

      .. code-block:: console
         :class: cmd-host

         $ nix profile upgrade qemu-system-generator
         $ systemctl --user daemon-reload
         $ systemctl --user start qemu-system-generator.service

      These units are linked in ``~/.config/systemd/user/`` and hide those
      of ``make install``. To remove them, and the generator:

      .. code-block:: console
         :class: cmd-host

         $ systemctl --user stop qemu-system-generator.path
         $ systemctl --user disable \
             qemu-system-generator.service qemu-system-generator.path
         $ nix profile remove qemu-system-generator

Build, install and enable:

.. code-block:: console
   :class: cmd-host

   $ make
   $ make install enable

``make install enable`` again upgrades, and ``make uninstall`` removes it.
``prefix`` moves the install. The machines' units call
``/usr/bin/qemu-system-x86_64`` on x86-64 or ``/usr/bin/qemu-system-aarch64``
on arm64, and ``/usr/libexec/virtiofsd``; the variables in ``build.rs``
change these paths.

.. note::

   ``make uninstall`` leaves the machines running, and the units the
   generator wrote in ``$XDG_RUNTIME_DIR/systemd/user/`` until your last
   session ends. ``make clean-units`` stops every machine, as
   ``systemctl --user stop`` does, and removes those units;
   ``make stop`` only stops the machines:

   .. code-block:: console
      :class: cmd-host

      $ make uninstall clean-units

.. note::

   A user manager runs no generator from your home
   (:cmd:`systemd.generator(7)`), so ``qemu-system-generator.service``
   runs it at login, and ``qemu-system-generator.path`` again whenever
   ``~/.config/qemu/systemd/`` changes.

System package
==============

A system package runs the generator for the system manager and every
user manager. Leave out the :ref:`user package <install-user>`, or each
machine's units are generated twice. Fedora has none yet.

.. tab-set::
   :sync-group: distro

   .. tab-item:: Debian
      :sync: debian

      .. include:: _deb-package.rst

   .. tab-item:: Ubuntu
      :sync: ubuntu

      Ubuntu 26.04 or later, for Rust 1.85:

      .. include:: _deb-package.rst

   .. tab-item:: Nix
      :sync: nix

      Root needs the experimental features too, since your
      ``~/.config/nix/nix.conf`` does not reach it (`configuration file`_):

      .. code-block:: console
         :class: cmd-host

         $ echo 'experimental-features = nix-command flakes' \
             | sudo tee --append /etc/nix/nix.conf

      Build as yourself, point a root profile at the build, and link both
      generators from it:

      .. code-block:: console
         :class: cmd-host

         $ out=$(nix build --print-out-paths --no-link)
         $ sudo "$(command -v nix)" build \
             --profile /nix/var/nix/profiles/qemu-system-generator "$out"
         $ sudo mkdir --parents /etc/systemd/system-generators /etc/systemd/user-generators
         $ sudo ln --symbolic --force \
             /nix/var/nix/profiles/qemu-system-generator/lib/systemd/system-generators/qemu-system-system-generator \
             /etc/systemd/system-generators/
         $ sudo ln --symbolic --force \
             /nix/var/nix/profiles/qemu-system-generator/lib/systemd/user-generators/qemu-system-user-generator \
             /etc/systemd/user-generators/
         $ sudo systemctl daemon-reload

      The first two commands again upgrade. ``/nix`` must be on the root
      file system: systemd runs generators before it mounts most others
      (:cmd:`systemd.generator(7)`).

   .. tab-item:: NixOS
      :sync: nixos

      Add the flake as an input of your system's flake and
      ``qemu-system-generator.nixosModules.default`` to its modules, then
      enable the `NixOS`_ module:

      .. code-block:: nix
         :caption: configuration.nix

         {
           virtualisation.qemu-system-generator.enable = true;
         }

      Its ``units`` option installs ``.qemu`` files under
      ``/etc/qemu/systemd/``, by name, as text or as a path.

The system manager reads ``.qemu`` files from ``/etc/qemu/systemd/``, a
user's from ``~/.config/qemu/systemd/``
(:doc:`qemu-systemd.unit(5) </man/qemu-systemd.unit.5>`).

.. _Linux File System Hierarchy: https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/
.. _QEMU: https://www.qemu.org/docs/master/system/invocation.html
.. _virtiofsd: https://gitlab.com/virtio-fs/virtiofsd
.. _NixOS: https://nixos.org/manual/nixos/stable/
.. _use-xdg-base-directories: https://nix.dev/manual/nix/latest/command-ref/conf-file.html#conf-use-xdg-base-directories
.. _configuration file: https://nix.dev/manual/nix/latest/command-ref/conf-file.html#configuration-file

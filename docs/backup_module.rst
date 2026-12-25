.. Document meta

:orphan:

.. |antsibull-internal-nbsp| unicode:: 0xA0
    :trim:

.. meta::
  :antsibull-docs: 2.30.0

.. Anchors

.. _ansible_collections.kaytus.ksmanage.backup_module:

.. Anchors: short name for ansible.builtin

.. Title

kaytus.ksmanage.backup module -- Backup server settings
+++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. Collection note

.. note::
    This module is part of the `kaytus.ksmanage collection <https://galaxy.ansible.com/ui/repo/published/kaytus/ksmanage/>`_ (version 5.0.0).

    It is not included in ``ansible-core``.
    To check whether it is installed, run :code:`ansible-galaxy collection list`.

    To install it, use: :code:`ansible\-galaxy collection install kaytus.ksmanage`.
    You need further requirements to be able to use this module,
    see :ref:`Requirements <ansible_collections.kaytus.ksmanage.backup_module_requirements>` for details.

    To use it in a playbook, specify: :code:`kaytus.ksmanage.backup`.

.. version_added

.. rst-class:: ansible-version-added

New in kaytus.ksmanage 1.0.0

.. contents::
   :local:
   :depth: 1

.. Deprecated


Synopsis
--------

.. Description

- Backup server settings on kaytus Server.


.. Aliases


.. Requirements

.. _ansible_collections.kaytus.ksmanage.backup_module_requirements:

Requirements
------------
The below requirements are needed on the host that executes this module.

- Python 3.7+
- ksmanage






.. Options

Parameters
----------

.. tabularcolumns:: \X{1}{3}\X{2}{3}

.. list-table::
  :width: 100%
  :widths: auto
  :header-rows: 1
  :class: longtable ansible-option-table

  * - Parameter
    - Comments

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-bak_file"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-bak_file:

      .. rst-class:: ansible-option-title

      **bak_file**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-bak_file" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string` / :ansible-option-required:`required`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Backup file or bak folder.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-host"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-host:

      .. rst-class:: ansible-option-title

      **host**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-host" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Specifies the DNS host name or address for connecting to the remote device over the specified transport. The value of host is used as the destination address for the transport.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-item"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-item:

      .. rst-class:: ansible-option-title

      **item**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-item" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string` / :ansible-option-required:`required`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Export item.

      The values for M5 modules are 'all', 'network', 'service', 'ntp', 'snmptrap', 'dns', 'smtp', 'ad', 'ldap', 'user', 'bios'.

      The values for M6 modules are 'all', 'network', 'service', 'ntp', 'snmptrap', 'kvm', 'ipmi', 'authentication', 'syslog'.

      The values for M7 modules are 'all', 'network', 'service', 'syslog', 'ncsi'.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"all"`
      - :ansible-option-choices-entry:`"network"`
      - :ansible-option-choices-entry:`"service"`
      - :ansible-option-choices-entry:`"ntp"`
      - :ansible-option-choices-entry:`"snmptrap"`
      - :ansible-option-choices-entry:`"dns"`
      - :ansible-option-choices-entry:`"smtp"`
      - :ansible-option-choices-entry:`"ad"`
      - :ansible-option-choices-entry:`"ldap"`
      - :ansible-option-choices-entry:`"user"`
      - :ansible-option-choices-entry:`"bios"`
      - :ansible-option-choices-entry:`"kvm"`
      - :ansible-option-choices-entry:`"ipmi"`
      - :ansible-option-choices-entry:`"authentication"`
      - :ansible-option-choices-entry:`"syslog"`
      - :ansible-option-choices-entry:`"ncsi"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-password"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-password:

      .. rst-class:: ansible-option-title

      **password**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-password" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Specifies the password to use to authenticate the connection to the remote device. If the value is not specified in the task, the value of environment variable :literal:`ANSIBLE\_NET\_PASSWORD` will be used instead.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-provider"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-provider:

      .. rst-class:: ansible-option-title

      **provider**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-provider" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`dictionary`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      A dict object containing connection details.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-indent"></div><div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-provider/host"></div>

      .. raw:: latex

        \hspace{0.02\textwidth}\begin{minipage}[t]{0.3\textwidth}

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-provider/host:

      .. rst-class:: ansible-option-title

      **host**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-provider/host" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

      .. raw:: latex

        \end{minipage}

    - .. raw:: html

        <div class="ansible-option-indent-desc"></div><div class="ansible-option-cell">

      Specifies the DNS host name or address for connecting to the remote device over the specified transport. The value of host is used as the destination address for the transport.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-indent"></div><div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-provider/password"></div>

      .. raw:: latex

        \hspace{0.02\textwidth}\begin{minipage}[t]{0.3\textwidth}

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-provider/password:

      .. rst-class:: ansible-option-title

      **password**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-provider/password" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

      .. raw:: latex

        \end{minipage}

    - .. raw:: html

        <div class="ansible-option-indent-desc"></div><div class="ansible-option-cell">

      Specifies the password to use to authenticate the connection to the remote device. If the value is not specified in the task, the value of environment variable :literal:`ANSIBLE\_NET\_PASSWORD` will be used instead.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-indent"></div><div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-provider/username"></div>

      .. raw:: latex

        \hspace{0.02\textwidth}\begin{minipage}[t]{0.3\textwidth}

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-provider/username:

      .. rst-class:: ansible-option-title

      **username**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-provider/username" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

      .. raw:: latex

        \end{minipage}

    - .. raw:: html

        <div class="ansible-option-indent-desc"></div><div class="ansible-option-cell">

      Configures the username to use to authenticate the connection to the remote device. If the value is not specified in the task, the value of environment variable :literal:`ANSIBLE\_NET\_USERNAME` will be used instead.


      .. raw:: html

        </div>


  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-username"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__parameter-username:

      .. rst-class:: ansible-option-title

      **username**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-username" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Configures the username to use to authenticate the connection to the remote device. If the value is not specified in the task, the value of environment variable :literal:`ANSIBLE\_NET\_USERNAME` will be used instead.


      .. raw:: html

        </div>


.. Attributes


.. Notes

Notes
-----

.. note::
   - Does not support :literal:`check\_mode`.

.. Seealso


.. Examples

Examples
--------

.. code-block:: yaml+jinja

    - name: Backup test
      hosts: ksmanage
      connection: local
      gather_facts: false
      vars:
        ksmanage:
          host: "{{ ansible_ssh_host }}"
          username: "{{ username }}"
          password: "{{ password }}"

      tasks:

      - name: "Backup server settings"
        kaytus.ksmanage.backup:
          bak_file: "/home/wbs/"
          item: "all"
          provider: "{{ ksmanage }}"



.. Facts


.. Return values

Return Values
-------------
Common return values are documented :ref:`here <common_return_values>`, the following are the fields unique to this module:

.. tabularcolumns:: \X{1}{3}\X{2}{3}

.. list-table::
  :width: 100%
  :widths: auto
  :header-rows: 1
  :class: longtable ansible-option-table

  * - Key
    - Description

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="return-changed"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__return-changed:

      .. rst-class:: ansible-option-title

      **changed**

      .. raw:: html

        <a class="ansibleOptionLink" href="#return-changed" title="Permalink to this return value"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`boolean`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Check to see if a change was made on the device.


      .. rst-class:: ansible-option-line

      :ansible-option-returned-bold:`Returned:` always


      .. raw:: html

        </div>


  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="return-Message"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__return-message:

      .. rst-class:: ansible-option-title

      **Message**

      .. raw:: html

        <a class="ansibleOptionLink" href="#return-Message" title="Permalink to this return value"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Messages returned after module execution.


      .. rst-class:: ansible-option-line

      :ansible-option-returned-bold:`Returned:` always


      .. raw:: html

        </div>


  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="return-State"></div>

      .. _ansible_collections.kaytus.ksmanage.backup_module__return-state:

      .. rst-class:: ansible-option-title

      **State**

      .. raw:: html

        <a class="ansibleOptionLink" href="#return-State" title="Permalink to this return value"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Status after module execution.


      .. rst-class:: ansible-option-line

      :ansible-option-returned-bold:`Returned:` always


      .. raw:: html

        </div>



..  Status (Presently only deprecated)


.. Authors

Authors
~~~~~~~

- WangBaoshan (@KSManageOSS)


.. Extra links

Collection links
~~~~~~~~~~~~~~~~

.. ansible-links::

  - title: "Issue Tracker"
    url: "https://github.com/KSManageOSS/kaytus.ksmanage/issues"
    external: true
  - title: "Repository (Sources)"
    url: "https://github.com/KSManageOSS/kaytus.ksmanage"
    external: true


.. Parsing errors

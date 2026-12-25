.. Document meta

:orphan:

.. |antsibull-internal-nbsp| unicode:: 0xA0
    :trim:

.. meta::
  :antsibull-docs: 2.30.0

.. Anchors

.. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module:

.. Anchors: short name for ansible.builtin

.. Title

kaytus.ksmanage.edit_snmp_trap module -- Set snmp trap
++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. Collection note

.. note::
    This module is part of the `kaytus.ksmanage collection <https://galaxy.ansible.com/ui/repo/published/kaytus/ksmanage/>`_ (version 5.0.0).

    It is not included in ``ansible-core``.
    To check whether it is installed, run :code:`ansible-galaxy collection list`.

    To install it, use: :code:`ansible\-galaxy collection install kaytus.ksmanage`.
    You need further requirements to be able to use this module,
    see :ref:`Requirements <ansible_collections.kaytus.ksmanage.edit_snmp_trap_module_requirements>` for details.

    To use it in a playbook, specify: :code:`kaytus.ksmanage.edit_snmp_trap`.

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

- Set snmp trap on kaytus Server.


.. Aliases


.. Requirements

.. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module_requirements:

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
        <div class="ansibleOptionAnchor" id="parameter-auth_password"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-auth_password:

      .. rst-class:: ansible-option-title

      **auth_password**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-auth_password" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the authentication password for the V3 trap.

      The password is a string of 8 to 16 alphanumeric characters.

      Required when :emphasis:`auth\_protocol` is either :literal:`SHA` or :literal:`MD5`.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-auth_protocol"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-auth_protocol:

      .. rst-class:: ansible-option-title

      **auth_protocol**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-auth_protocol" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Choose the authentication protocol for the V3 trap.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"NONE"`
      - :ansible-option-choices-entry:`"SHA"`
      - :ansible-option-choices-entry:`"MD5"`
      - :ansible-option-choices-entry:`"SHA256"`
      - :ansible-option-choices-entry:`"SHA384"`
      - :ansible-option-choices-entry:`"SHA512"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-community"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-community:

      .. rst-class:: ansible-option-title

      **community**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-community" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Community of v1/v2c.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-contact"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-contact:

      .. rst-class:: ansible-option-title

      **contact**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-contact" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the contact, can be NULL.

      Only the M5 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-engine_id"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-engine_id:

      .. rst-class:: ansible-option-title

      **engine_id**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-engine_id" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Specifies an engine identifier for the V3 trap. The value should be string of 10 to 48 hex characters, must be even, can be NULL.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-event_severity"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-event_severity:

      .. rst-class:: ansible-option-title

      **event_severity**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-event_severity" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Event Severity.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"all"`
      - :ansible-option-choices-entry:`"warning"`
      - :ansible-option-choices-entry:`"critical"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-host"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-host:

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
        <div class="ansibleOptionAnchor" id="parameter-host_id"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-host_id:

      .. rst-class:: ansible-option-title

      **host_id**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-host_id" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Host id.

      Only the M6 model supports this parameter.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"HostName"`
      - :ansible-option-choices-entry:`"SerialNum"`
      - :ansible-option-choices-entry:`"AssertTag"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-location"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-location:

      .. rst-class:: ansible-option-title

      **location**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-location" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the host location, can be NULL.

      Only the M5 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-os"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-os:

      .. rst-class:: ansible-option-title

      **os**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-os" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the host operating system, can be NULL.

      Only the M5 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-password"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-password:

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
        <div class="ansibleOptionAnchor" id="parameter-priv_password"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-priv_password:

      .. rst-class:: ansible-option-title

      **priv_password**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-priv_password" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the privacy password for the V3 trap.

      The password is a string of 8 to 16 alphanumeric characters.

      Required when :emphasis:`priv\_protocol` is either :literal:`DES` or :literal:`AES`.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-priv_protocol"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-priv_protocol:

      .. rst-class:: ansible-option-title

      **priv_protocol**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-priv_protocol" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Choose the privacy protocol for the V3 trap.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"NONE"`
      - :ansible-option-choices-entry:`"DES"`
      - :ansible-option-choices-entry:`"AES"`
      - :ansible-option-choices-entry:`"AES128"`
      - :ansible-option-choices-entry:`"AES256"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-provider"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-provider:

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

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-provider/host:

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

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-provider/password:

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

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-provider/username:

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
        <div class="ansibleOptionAnchor" id="parameter-system_id"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-system_id:

      .. rst-class:: ansible-option-title

      **system_id**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-system_id" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the system ID, can be NULL.

      Only the M5 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-system_name"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-system_name:

      .. rst-class:: ansible-option-title

      **system_name**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-system_name" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the system name, can be NULL.

      Only the M5 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-trap_port"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-trap_port:

      .. rst-class:: ansible-option-title

      **trap_port**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-trap_port" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`integer`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set a port for the SNMP trap in the range of 1 to 65535.

      Only the M5 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-username"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-username:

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

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-v3username"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-v3username:

      .. rst-class:: ansible-option-title

      **v3username**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-v3username" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set the username for the V3 trap.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-version"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__parameter-version:

      .. rst-class:: ansible-option-title

      **version**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-version" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`integer`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      SNMP trap version, 1 is v1, 2 is v2c(v2), 3 is v3, 0 is disable snmp trap.

      Only the M6 model supports :literal:`0` Settings.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`0`
      - :ansible-option-choices-entry:`1`
      - :ansible-option-choices-entry:`2`
      - :ansible-option-choices-entry:`3`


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

    - name: Trap test
      hosts: ksmanage
      no_log: true
      connection: local
      gather_facts: false
      vars:
        ksmanage:
          host: "{{ ansible_ssh_host }}"
          username: "{{ username }}"
          password: "{{ password }}"

      tasks:

      - name: "Set snmp trap v2c"
        kaytus.ksmanage.edit_snmp_trap:
          version: 2
          event_severity: "warning"
          community: "test"
          system_name: "test"
          provider: "{{ ksmanage }}"

      - name: "Set snmp trap v3"
        kaytus.ksmanage.edit_snmp_trap:
          version: 3
          event_severity: "all"
          v3username: "test"
          engine_id: "1234567890"
          auth_protocol: "SHA"
          auth_password: "12345678"
          priv_protocol: "AES"
          priv_password: "123454678"
          trap_port: 162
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

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__return-changed:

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

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__return-message:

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

      .. _ansible_collections.kaytus.ksmanage.edit_snmp_trap_module__return-state:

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

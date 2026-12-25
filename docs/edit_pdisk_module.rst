.. Document meta

:orphan:

.. |antsibull-internal-nbsp| unicode:: 0xA0
    :trim:

.. meta::
  :antsibull-docs: 2.30.0

.. Anchors

.. _ansible_collections.kaytus.ksmanage.edit_pdisk_module:

.. Anchors: short name for ansible.builtin

.. Title

kaytus.ksmanage.edit_pdisk module -- Set physical disk
++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. Collection note

.. note::
    This module is part of the `kaytus.ksmanage collection <https://galaxy.ansible.com/ui/repo/published/kaytus/ksmanage/>`_ (version 5.0.0).

    It is not included in ``ansible-core``.
    To check whether it is installed, run :code:`ansible-galaxy collection list`.

    To install it, use: :code:`ansible\-galaxy collection install kaytus.ksmanage`.
    You need further requirements to be able to use this module,
    see :ref:`Requirements <ansible_collections.kaytus.ksmanage.edit_pdisk_module_requirements>` for details.

    To use it in a playbook, specify: :code:`kaytus.ksmanage.edit_pdisk`.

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

- Set physical disk on kaytus Server.


.. Aliases


.. Requirements

.. _ansible_collections.kaytus.ksmanage.edit_pdisk_module_requirements:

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
        <div class="ansibleOptionAnchor" id="parameter-action"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-action:

      .. rst-class:: ansible-option-title

      **action**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-action" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Action while set physical drive hotspare.

      Required when :emphasis:`option=HS`.

      Only the M5 model supports this parameter.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"remove"`
      - :ansible-option-choices-entry:`"global"`
      - :ansible-option-choices-entry:`"dedicate"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-ctrl_id"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-ctrl_id:

      .. rst-class:: ansible-option-title

      **ctrl_id**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-ctrl_id" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`integer`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Raid controller ID.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-device_id"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-device_id:

      .. rst-class:: ansible-option-title

      **device_id**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-device_id" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`integer`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Physical drive id.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-duration"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-duration:

      .. rst-class:: ansible-option-title

      **duration**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-duration" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`integer`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Duration range is 1\-255, physical drive under PMC raid controller.

      Required when :emphasis:`option=LOC`.

      Only the M6 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-encl"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-encl:

      .. rst-class:: ansible-option-title

      **encl**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-encl" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      IsEnclAffinity while set physical drive hotspare.

      Required when :emphasis:`option=HS` and :emphasis:`action=dedicate`.

      Only the M5 model supports this parameter.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"yes"`
      - :ansible-option-choices-entry:`"no"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-host"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-host:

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
        <div class="ansibleOptionAnchor" id="parameter-logical_drivers"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-logical_drivers:

      .. rst-class:: ansible-option-title

      **logical_drivers**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-logical_drivers" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`list` / :ansible-option-elements:`elements=integer`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Logical Drivers while set physical drive hotspare, input multiple Logical Drivers index like 0, 1, 2.....

      Required when :emphasis:`option=HS` and :emphasis:`action=dedicate`.

      Only the M5 model supports this parameter.


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-option"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-option:

      .. rst-class:: ansible-option-title

      **option**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-option" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      Set operation options for a physical disk.

      UG is Unconfigured Good, UB is Unconfigured Bad.

      OFF is offline, FAIL is Failed, RBD is Rebuild.

      ON is Online, JB is JBOD, ES is Drive Erase stop.

      EM is Drive Erase Simple, EN is Drive Erase Normal.

      ET is Drive Erase Through, LOC is Locate, STL is Stop Locate.

      HS is Hot spare.

      Only the M5 model supports :literal:`HS` Settings.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"UG"`
      - :ansible-option-choices-entry:`"UB"`
      - :ansible-option-choices-entry:`"OFF"`
      - :ansible-option-choices-entry:`"FAIL"`
      - :ansible-option-choices-entry:`"RBD"`
      - :ansible-option-choices-entry:`"ON"`
      - :ansible-option-choices-entry:`"JB"`
      - :ansible-option-choices-entry:`"ES"`
      - :ansible-option-choices-entry:`"EM"`
      - :ansible-option-choices-entry:`"EN"`
      - :ansible-option-choices-entry:`"ET"`
      - :ansible-option-choices-entry:`"LOC"`
      - :ansible-option-choices-entry:`"STL"`
      - :ansible-option-choices-entry:`"HS"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-password"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-password:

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

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-provider:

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

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-provider/host:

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

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-provider/password:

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

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-provider/username:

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
        <div class="ansibleOptionAnchor" id="parameter-revertible"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-revertible:

      .. rst-class:: ansible-option-title

      **revertible**

      .. raw:: html

        <a class="ansibleOptionLink" href="#parameter-revertible" title="Permalink to this option"></a>

      .. ansible-option-type-line::

        :ansible-option-type:`string`

      .. raw:: html

        </div>

    - .. raw:: html

        <div class="ansible-option-cell">

      IsRevertible while set physical drive hotspare.

      Required when :emphasis:`option=HS` and :emphasis:`action=dedicate`.

      Only the M5 model supports this parameter.


      .. rst-class:: ansible-option-line

      :ansible-option-choices:`Choices:`

      - :ansible-option-choices-entry:`"yes"`
      - :ansible-option-choices-entry:`"no"`


      .. raw:: html

        </div>

  * - .. raw:: html

        <div class="ansible-option-cell">
        <div class="ansibleOptionAnchor" id="parameter-username"></div>

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__parameter-username:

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

    - name: Edit pdisk test
      hosts: ksmanage
      connection: local
      gather_facts: false
      vars:
        ksmanage:
          host: "{{ ansible_ssh_host }}"
          username: "{{ username }}"
          password: "{{ password }}"

      tasks:

      - name: "Edit pdisk"
        kaytus.ksmanage.edit_pdisk:
          ctrl_id: 0
          device_id: 1
          option: "LOC"
          provider: "{{ ksmanage }}"

      - name: "M5 Edit pdisk"
        kaytus.ksmanage.edit_pdisk:
          ctrl_id: 0
          device_id: 1
          option: "HS"
          action: "dedicate"
          revertible: "yes"
          encl: "yes"
          logical_drivers: 1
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

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__return-changed:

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

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__return-message:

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

      .. _ansible_collections.kaytus.ksmanage.edit_pdisk_module__return-state:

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

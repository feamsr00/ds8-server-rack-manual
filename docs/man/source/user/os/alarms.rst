.. _os-alarms:

5.20 Alarms (Alarm Manager)
===========================

.. index::
   single: Alarms (Alarm Manager)
   single: Alarm list

Alarms keeps one list of everything that is in alarm, whatever raised it: the rack itself, its processors, rules, library tasks, dashboard tiles, sequences and linked racks. Each alarm has a priority, and a new alarm sounds until someone acknowledges it. It is program 14 in the System group. Open it from the start menu, by pressing **MUTE** with the modifier held, with **F3** in :ref:`5.14 Dashboard <os-dashboard>`, or by clicking the alarm mark that appears in the taskbar beside the temperature: red and flashing while an alarm is new, orange once all are acknowledged, grey while muted.

5.20.1 Screen
-------------


.. _figure-5-16:

.. figure:: /images/os-alarms.png
   :alt: Alarm Manager, Active tab: one P2 alarm, Running on the UPS battery, state OVER, with its details below the list
   :width: 100%

   **Figure 5-16** The Active tab with one alarm. The rack ran on its UPS battery at 14:48; mains is back, so the alarm is over, but it stays in the list until someone acknowledges it.

The program has two tabs. **Active** lists the alarms that are still current or not yet acknowledged; **History** lists the last 40 alarms that have ended and been acknowledged. The line above the list counts the alarms in the list, how many of them are new, and the entries in the history.

Each row shows the alarm's priority, its state, when it was raised and when it was acknowledged, and its text. Unacknowledged alarms come first, then the higher priorities, then the newest. The panel below the list shows the selected alarm in full: its text, priority and source, when it was raised, acknowledged and over, and how long it stays shelved.

.. _table-5-25:

.. table:: **Table 5-25** Alarm states

   +---------+-----------------------------------------------------------------+
   | State   | Meaning                                                         |
   +=========+=================================================================+
   | NEW     | The cause is present and nobody has acknowledged the alarm. New |
   |         | alarms sound the rack's alarm                                   |
   +---------+-----------------------------------------------------------------+
   | ACK     | The cause is still present, but the alarm has been acknowledged |
   +---------+-----------------------------------------------------------------+
   | OVER    | The cause has gone, but the alarm has not been acknowledged     |
   |         | yet                                                             |
   +---------+-----------------------------------------------------------------+
   | SHELVED | Set aside for an hour: it neither sounds nor counts             |
   +---------+-----------------------------------------------------------------+

An alarm leaves the Active tab for the History tab once its cause has gone and it has been acknowledged. The list and the history are kept in the save.

5.20.2 Keys
-----------


.. _table-5-26:

.. table:: **Table 5-26** Alarms keys

   +------------------------------+------------------------------------------------------+
   | Key                          | What it does                                         |
   +==============================+======================================================+
   | **UP** / **DN**, **PG+** /   | Select an alarm                                      |
   | **PG-**                      |                                                      |
   +------------------------------+------------------------------------------------------+
   | **F1** or **ENT**            | Acknowledges the selected alarm                      |
   +------------------------------+------------------------------------------------------+
   | **F2**                       | Acknowledges every alarm in the list                 |
   +------------------------------+------------------------------------------------------+
   | **F3**                       | Changes the alarm's priority: P1, P2, P3 in turn.    |
   |                              | System alarms keep theirs                            |
   +------------------------------+------------------------------------------------------+
   | **F4**                       | Shelves the alarm for an hour, which also            |
   |                              | acknowledges it; pressed again, brings it back       |
   +------------------------------+------------------------------------------------------+
   | **TAB** or **F5**            | Switches between the Active and History tabs         |
   +------------------------------+------------------------------------------------------+
   | **CLR**                      | On the History tab, clears the history after asking  |
   |                              | first; the event log keeps its own record            |
   +------------------------------+------------------------------------------------------+

A changed priority is remembered for that source, so the alarm keeps it the next time it is raised. For a rule, it becomes the rule's priority, which the Rules program shows as ALARM P\ *n*. Priorities are saved with the rest of the automation.

5.20.3 Where alarms come from
-----------------------------

.. index::
   single: Alarm sources

.. _table-5-27:

.. table:: **Table 5-27** Alarm sources

   +---------------------+------------------------------------------------+----------+
   | Source              | Raised while                                   | Priority |
   +=====================+================================================+==========+
   | System              | The core is at or above the alarm temperature  | P2       |
   |                     | ("Core temperature high")                      |          |
   +---------------------+------------------------------------------------+----------+
   | System              | The rack runs on its UPS battery; "UPS battery | P2; P1   |
   |                     | low" once the charge is low                    | when low |
   +---------------------+------------------------------------------------+----------+
   | System              | There is no air filter in the service bay      | P2       |
   +---------------------+------------------------------------------------+----------+
   | Processor *n*       | The processor has stopped with an error        | P3       |
   +---------------------+------------------------------------------------+----------+
   | Rule *n*            | A rule whose THEN is "Raise alarm" is active   | P2, or   |
   |                     |                                                | the      |
   |                     |                                                | rule's   |
   +---------------------+------------------------------------------------+----------+
   | Library task *n*    | A room-alarm or leak-alarm task is in alarm    | P2       |
   +---------------------+------------------------------------------------+----------+
   | Dashboard tile *n*  | The tile's reading is outside its limits and   | P2       |
   |                     | its alarm is on                                |          |
   +---------------------+------------------------------------------------+----------+
   | Sequence *n*        | The sequence has stopped with a fault          | P1       |
   +---------------------+------------------------------------------------+----------+
   | Sequence message    | A Message step was reached; lasts until        | P1–P3,   |
   |                     | acknowledged                                   | as set   |
   +---------------------+------------------------------------------------+----------+
   | Linked rack         | A linked rack has an alarm, while this rack    | As       |
   |                     | shows linked alarms (see                       | there    |
   |                     | :ref:`5.21 Links <os-links>`)                  |          |
   +---------------------+------------------------------------------------+----------+

Every new alarm, apart from those of rules, is logged as an error, "ALARM P\ *n*: *text*", and its end as "Alarm over: *text*". Rules log their own messages (see :ref:`Appendix C <app-c>`). Acknowledging a linked rack's alarm here silences it on this rack only; **F1** in Links acknowledges it on the rack it came from.

5.20.4 The alarm and the alarm list
-----------------------------------

.. index::
   single: Acknowledging an alarm

The rack's alarm, with its beacon and beeper, follows the alarm list. It sounds while the **ALRM** switch is on, **MAINT** is off and the list holds at least one new alarm, and it also sounds for as long as the rack is overheated. Acknowledging every new alarm therefore silences it. **MUTE** silences it too, but only until nothing is left to sound the alarm, so alarms raised in the meantime stay silent as well: acknowledge alarms rather than mute them. While storage is offline, the list cannot be updated, so the rack then sounds the alarm directly when it runs on battery, is above its alarm temperature or has no air filter. The alarm itself is described in :ref:`4.13 <sec-4-13>`.

**Requirements:** The front panel must not be locked with **LOCK**.

1. Open Alarms, for example by pressing **MUTE** with the modifier held.
2. Read the alarm at the top of the list and its details below.
3. Press **F1** to acknowledge it, or **F2** to acknowledge them all.

**Result:** The alarm stops sounding, and the alarm stays in the list as ACK until its cause has gone. Then it moves to the history.

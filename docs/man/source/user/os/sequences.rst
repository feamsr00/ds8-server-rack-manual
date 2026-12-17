.. _os-sequences:

5.19 Sequences (Sequence Control)
=================================

.. index::
   single: Sequences (Sequence Control)

Sequences run a list of steps in order, each step starting when the one before it is done: set a device, wait, wait until a reading is right, recall a scene, and so on. Where a rule reacts to one condition, a sequence carries out a procedure, such as starting up a furnace or filling a tank in stages. The rack holds eight sequences of up to 16 steps each, and they run inside it with no chip at all. It is program 13 in the Automation group; open it with **HOME**, then **6**.

5.19.1 Screen
-------------


.. _figure-5-15:

.. figure:: /images/os-sequences.png
   :alt: Sequence Control with eight sequence tabs, sequence 1 holding one step, Wait 5 s, and the step's fields on the right
   :width: 100%

   **Figure 5-15** Sequence 1 with a single step, a 5 s wait. The fields on the right belong to the selected step; those that the step does not use show a dash.

The tabs across the top are the eight sequences, each with its number, its name and a small square that shows its state. In brackets is the number of steps, or, while the sequence runs, the step it is on. The list below shows the selected sequence's steps, each with its number, what it does and a marker on the step being carried out: RUN, WAIT with the seconds waited so far, or FAULT.

On the right are the fields of the selected step, and below them how many times the sequence has run and a note on how its last run ended, such as "ran to the last step" or the reason for a fault. The hint line explains the selected field.

5.19.2 Keys
-----------


.. _table-5-23:

.. table:: **Table 5-23** Sequences keys

   +------------------------------+------------------------------------------------------+
   | Key                          | What it does                                         |
   +==============================+======================================================+
   | **TAB**                      | Selects the next sequence; with the modifier, the    |
   |                              | previous one                                         |
   +------------------------------+------------------------------------------------------+
   | **UP** / **DN**              | Select a step                                        |
   +------------------------------+------------------------------------------------------+
   | **<** / **>**                | Move between the step's fields                       |
   +------------------------------+------------------------------------------------------+
   | **INC** / **DEC** or **ENT** | Change the selected field; type digits and press     |
   |                              | **ENT** for a number or a time                       |
   +------------------------------+------------------------------------------------------+
   | **F1**                       | Starts or stops the sequence; on a sequence stopped  |
   |                              | by a fault, resets it                                |
   +------------------------------+------------------------------------------------------+
   | **F2**                       | Adds a step after the selected one: a 5 s wait,      |
   |                              | ready to be changed                                  |
   +------------------------------+------------------------------------------------------+
   | **F3**                       | Copies the selected step                             |
   +------------------------------+------------------------------------------------------+
   | **F4**                       | Deletes the selected step                            |
   +------------------------------+------------------------------------------------------+
   | **PG+** / **PG-**            | Move the selected step up or down                    |
   +------------------------------+------------------------------------------------------+
   | **F5**                       | Gives the sequence the next name from the list;      |
   |                              | with the modifier, the previous one                  |
   +------------------------------+------------------------------------------------------+

A running sequence cannot be changed: adding, copying, deleting or moving a step asks you to stop it with **F1** first. The names on offer are Sequence, Start-up, Shutdown, Airlock, Filling, Purge, Morning, Night, Alert, Harvest, Smelting and Custom. Jump steps keep pointing at the same step when steps are added or deleted above it.

5.19.3 Steps
------------

.. index::
   single: Sequence steps

.. _table-5-24:

.. table:: **Table 5-24** Step kinds
   :widths: 16 26 58

   +----------------+--------------------------------------+-------------------------------------------------+
   | Step           | Fields                               | What it does                                    |
   +================+======================================+=================================================+
   | Set device     | Device, setting, value               | Sets one of 8 settings on the device to the     |
   |                |                                      | value. The step waits until the write succeeds, |
   |                |                                      | and faults after 10 s                           |
   +----------------+--------------------------------------+-------------------------------------------------+
   | Set all alike  | Device, setting, value               | The same for every device of the same type on   |
   |                |                                      | the rack's data network                         |
   +----------------+--------------------------------------+-------------------------------------------------+
   | Wait           | Seconds                              | Waits the given time, at least 1 s              |
   +----------------+--------------------------------------+-------------------------------------------------+
   | Wait until     | Device, reading, comparison, number, | Waits until the device's reading compares true  |
   |                | timeout                              | with the number (>, <, >=, <=, = or !=). With a |
   |                |                                      | timeout other than 0, faults when the time runs |
   |                |                                      | out                                             |
   +----------------+--------------------------------------+-------------------------------------------------+
   | Recall scene   | Scene                                | Recalls scene 1–8 (see                          |
   |                |                                      | :ref:`5.16 Scenes <os-scenes>`)                 |
   +----------------+--------------------------------------+-------------------------------------------------+
   | Message        | Priority                             | Puts "Sequence *n* *name*: step *k* reached" in |
   |                |                                      | the alarm list with priority P1, P2 or P3,      |
   |                |                                      | where it stays until someone acknowledges it    |
   |                |                                      | (see :ref:`5.20 Alarms <os-alarms>`)            |
   +----------------+--------------------------------------+-------------------------------------------------+
   | Start sequence | Number                               | Starts another sequence, 1–8, unless it is      |
   |                |                                      | already running, and carries on at once         |
   +----------------+--------------------------------------+-------------------------------------------------+
   | Jump to step   | Step, times                          | Goes back (or forward) to the given step. With  |
   |                |                                      | times at 0 it always jumps; otherwise it jumps  |
   |                |                                      | that many times and then lets the sequence      |
   |                |                                      | carry on                                        |
   +----------------+--------------------------------------+-------------------------------------------------+
   | End            | —                                    | Ends the sequence here                          |
   +----------------+--------------------------------------+-------------------------------------------------+

The reading of a Wait until step can be any value the device reports, including the contents of its slots, which appear as "Slot *n*" followed by the slot value. Only settings the device accepts and readings it can report are offered.

5.19.4 How sequences run
------------------------

.. index::
   single: How sequences run

Sequences run inside the rack in the half-second automation cycle, alongside rules, scenes and library tasks, whichever program is on the screen.

- **Steps follow each other at once.** Steps that do not wait are carried out one after the other in the same cycle, up to 16 of them, so a run of settings takes effect together.
- **A sequence ends** when it runs past its last step or reaches an End step. The event log records that it is done, and the run counter goes up by one.
- **A fault stops the sequence.** A Set device step that cannot write for 10 s, or a Wait until step that runs out of time, stops the sequence with a fault. The fault is logged as an error and raised as a P1 alarm, which lasts until you reset the sequence with **F1**.
- **Rules can start sequences.** A rule whose THEN is "Start sequence" starts it when its condition is met; its ELSE can stop the sequence when the condition ends, or let it run (see :ref:`5.15 Rules <os-rules>`). A Start sequence step lets one sequence start another.
- **Sequences need the rack online.** Like the other automation, they pause while the rack is offline, overheated or in setup, and while the rack stands by for a linked rack (see :ref:`5.21 Links <os-links>`).

Sequences are kept in the save, and they travel with the rest of the automation when it is saved to a drive with **F5** in Rules.

.. admonition:: CAUTION
   :class: warning

   A Wait until step with a timeout of 0 waits for as long as it takes, which may be for ever if the reading never comes. Give such steps a timeout, so that a stuck sequence raises a fault instead of waiting in silence. A Set all alike step acts on every device of its type on the rack's data network, including devices in rooms you may not be thinking about.

5.19.5 Creating a sequence
--------------------------

.. index::
   single: Creating a sequence

This example fills a tank in stages: it opens a valve, waits until the tank reaches 5,000 kPa, closes the valve again and reports that it is done.

**Requirements:** The valve and the tank's sensor or the tank itself must be on the rack's data network.

1. Press **TAB** until the sequence you want is selected, and press **F5** until it is called Filling.
2. Press **F2** to add a step. With the step field selected, press **DEC** twice so that it reads Set device, then set the device to the valve, the setting to On and the value to 1.
3. Press **F2** again and press **INC** once to make the new step a Wait until. Set the device to the tank, the reading to Pressure, the comparison to >=, the number to 5000 and the timeout to 600 s.
4. Add a Set device step that sets the valve's On to 0.
5. Add a Message step with priority P3.
6. Press **F1** to start the sequence.

**Result:** The valve opens at once and closes when the tank reaches 5,000 kPa, and a P3 message appears in the alarm list for someone to acknowledge. If the tank has not filled after 10 minutes, the sequence stops with a fault instead, and the valve stays open until you deal with it.

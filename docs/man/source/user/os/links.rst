.. _os-links:

5.21 Links (Modules and Links)
==============================

.. index::
   single: Links (Modules and Links)
   single: Linked racks

Links shows the modules in the rack's four module bays and the other DS-8 racks it is linked to. Linked racks can see each other's alarms, back each other's drives up, and stand in for each other: one rack stands by while its partner runs the automation, and takes over when the partner goes quiet. It is program 15 in the Logic group; open it from the start menu. The modules themselves, and how to fit them, are described in :ref:`3.8 Modules <sec-3-8>`.

5.21.1 Screen
-------------


.. _figure-5-17:

.. figure:: /images/os-links.png
   :alt: Modules and Links with CPX-1 clock x2 in bay 1, RF-1 on air in bay 2, NET-1 cable ok in bay 3, bay 4 empty, and no linked racks yet
   :width: 100%

   **Figure 5-17** Three modules fitted: a CPX-1 doubling the processor clock, an RF-1 on the air and a NET-1 with its data cable. No other rack is linked yet, so the panel at the bottom explains how links are made.

The four boxes at the top are the module bays at the rear, each showing its module and the module's state: "clock x\ *n*" for a CPX-1, "cable ok" or "no data cable" for a NET-1, and "on air" or "off" for an RF-1. Below them, a line counts the linked racks and says whether their alarms are shown here and whether this rack stands by for another.

The list shows the linked racks, nearest first. Each row gives the rack's name, whether it is linked by cable or by radio, its distance, its state (running, standby, no storage, OVERHEAT or off), its core temperature, its alarms with the number of new ones, and its role towards this rack: "backs us" when it stands by for this rack, and "we wait" or "took over" when this rack stands by for it. The panel at the bottom lists the selected rack's alarms.

Racks are listed by their names, so give each rack its own name with a labeller before you link them.

5.21.2 Keys
-----------


.. _table-5-28:

.. table:: **Table 5-28** Links keys

   +-------------------+------------------------------------------------------+
   | Key               | What it does                                         |
   +===================+======================================================+
   | **UP** / **DN**   | Select a linked rack                                 |
   +-------------------+------------------------------------------------------+
   | **F1** or **ENT** | Acknowledges every alarm on the selected rack        |
   +-------------------+------------------------------------------------------+
   | **F2**            | Shows the alarms of linked racks in this rack's      |
   |                   | alarm list, or stops showing them. On from the       |
   |                   | start                                                |
   +-------------------+------------------------------------------------------+
   | **F3**            | Makes this rack stand by for the selected rack;      |
   |                   | pressed again, switches standby off                  |
   +-------------------+------------------------------------------------------+
   | **F4**            | Copies the drive in the selected bay onto the drive  |
   |                   | in the same bay of the selected rack, after asking   |
   |                   | first. **BAY-** and **BAY+** select the bay          |
   +-------------------+------------------------------------------------------+

5.21.3 How racks are linked
---------------------------

.. index::
   single: NET-1
   single: RF-1

Two racks are linked when both have the same kind of link module and can reach each other.

- **By cable:** Both racks have a NET-1 in a module bay, and their data cables belong to the same data network.
- **By radio:** Both racks have an RF-1, the other rack is running, and the two are at most 3 km apart. Radio suits outposts that no cable reaches.

A rack looks for linked racks every 2 s, and only while it is online. Where two racks could be linked both ways, the cable link is used.

5.21.4 Standby
--------------

.. index::
   single: Standby

Standby lets two racks share one base's automation without both of them acting on it. The rack that stands by keeps its rules, library tasks, print jobs, sequences and dashboard tiles, but runs none of them while its partner runs. Its alarm list keeps working.

- **While the partner runs,** meaning it is linked and online and not on standby itself, this rack waits. The event log notes "Standby: *partner* runs, automation waits".
- **When the partner has not been seen for 15 s,** because it lost power, went offline or the link was lost, this rack takes over. It logs a warning and re-applies its rules, as it does after a power-up.
- **When the partner comes back,** this rack waits again.

Standby holds back the automation only. IC10 programs keep running on both racks. The re-application of rules and the start-up scene after a power-up, or when mains returns, also happen on a rack that stands by (see :ref:`5.3 <sec-5-3>`). A rack cannot stand by for a rack that already stands by for it.

.. admonition:: WARNING
   :class: danger

   A rack on standby starts acting 15 s after it loses its partner, with its own rules, tasks and sequences, whether or not they still match what the partner was doing. Give the two racks the same automation, for example by saving it to a drive on one rack and loading it on the other, and test a takeover before you rely on it.

5.21.5 Backing up a drive to a linked rack
------------------------------------------

.. index::
   single: Backing up a drive

**Requirements:** Both racks must have a drive in the same bay, and the linked rack's write protection (**WP**) must be off.

1. Select the bay with **BAY-** and **BAY+**.
2. Select the linked rack with **UP** and **DN**.
3. Press **F4** and confirm the question.

**Result:** The drive on the linked rack is overwritten with a copy of yours: its cells, its eight program slots, and its automation and patch-field backups, as **CPYD** copies a drive within one rack. Both racks record the backup in their event logs.

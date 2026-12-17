.. _os-dashboard:

5.14 Dashboard (Base Dashboard)
===============================

.. index::
   single: Dashboard (Base Dashboard)

Dashboard shows the values that matter in your base on up to eight tiles, each with a short history and, if you want, an alarm when the value leaves its limits. Without tiles, or at a key press, it lists every device on the data network instead. Below either view is a summary of the alarm list. It is program 12 in the Automation group; open it with **HOME**, then **1**. It is the closest thing the rack has to a control-room wall.

5.14.1 Screen
-------------


The header line counts the devices, the rules (and how many of them are active), the library tasks running and the sequences running.

- **Tiles:** Each tile shows a device's name, the value it reads, and the current reading in large figures, with a small graph of the last two minutes underneath. A small bell beside the value's name shows that the tile's alarm is on. A tile with its alarm on turns red while its reading is outside its limits; a tile whose device gives no reading shows its value in grey.
- **All devices:** The device list shows each device's name, type and main value: its pressure, temperature, charge, power, oxygen or on/off state, whichever suits the device.
- **Alarms:** Under both views, the Alarms panel lists the entries in the alarm list with their priority and the time they were raised, marked with ! while they are new and "(over)" once their cause has gone. When there are none, it says that all is quiet. The list itself, with everything that can raise an alarm, is in :ref:`5.20 Alarms <os-alarms>`.

5.14.2 Keys
-----------


.. _table-5-16:

.. table:: **Table 5-16** Dashboard keys

   +-----------------------------------------------+------------------------------------------------+
   | Key                                           | What it does                                   |
   +===============================================+================================================+
   | **UP** / **DN**, **PG+** / **PG-**, **TAB**   | Scroll the device list                         |
   +-----------------------------------------------+------------------------------------------------+
   | **F1**                                        | Opens :ref:`5.15 Rules <os-rules>`             |
   +-----------------------------------------------+------------------------------------------------+
   | **F2**                                        | Opens the running tasks in                     |
   |                                               | :ref:`5.17 Library <os-library>`               |
   +-----------------------------------------------+------------------------------------------------+
   | **F3**                                        | Opens :ref:`5.20 Alarms <os-alarms>`           |
   +-----------------------------------------------+------------------------------------------------+
   | **F4**                                        | Starts designing tiles                         |
   +-----------------------------------------------+------------------------------------------------+
   | **F5**                                        | Switches between your tiles and the list of    |
   |                                               | all devices                                    |
   +-----------------------------------------------+------------------------------------------------+
   | Designing: **UP** / **DN**, **TAB**           | Select a tile                                  |
   +-----------------------------------------------+------------------------------------------------+
   | Designing: **<** / **>**                      | Move between the tile's fields                 |
   +-----------------------------------------------+------------------------------------------------+
   | Designing: **INC** / **DEC** or **ENT**       | Change the selected field; type digits and     |
   |                                               | press **ENT** for a limit                      |
   +-----------------------------------------------+------------------------------------------------+
   | Designing: **F1**                             | Adds a tile after the selected one             |
   +-----------------------------------------------+------------------------------------------------+
   | Designing: **F2**                             | Removes the selected tile                      |
   +-----------------------------------------------+------------------------------------------------+
   | Designing: **F3**                             | Moves the selected tile one place earlier      |
   +-----------------------------------------------+------------------------------------------------+
   | Designing: **F4** or **ESC**                  | Ends the design                                |
   +-----------------------------------------------+------------------------------------------------+

5.14.3 Tiles
------------

.. index::
   single: Dashboard tiles

A tile has five fields, which appear under the tiles while you design them.

- **Device:** Any device on the data network. Pick it with **INC** and **DEC**, or click it in the list that opens.
- **Shows:** The value the tile reads. When you pick a device, the tile chooses a common value the device reports, such as its pressure or temperature; you can choose any other value it reports, including the contents of its slots.
- **Low limit** and **high limit:** The range the reading should stay in. **INC** or **DEC** on an empty limit starts it at the current reading, rounded, and **ENT** with no digits typed removes it again.
- **Alarm:** "outside the limits" turns the tile red and raises a P2 alarm while the reading is above the high limit or below the low one. With "off", the limits have no effect.

Once a reading is outside a limit, it has to come back by 1 % of the limit, and at least 1, before the alarm ends, so a reading that hovers at the limit does not raise an alarm with every sample. The tiles take a sample every 4 s and keep the last 30. The tiles are kept in the save, although their graphs start empty after loading, and they travel with the rest of the automation when it is saved to a drive with **F5** in Rules.

5.14.4 Watching a value with a tile
-----------------------------------

.. index::
   single: Watching a value with a tile

**Requirements:** The device must be on the rack's data network, and fewer than eight tiles may be in use.

1. Press **F4** to start the design, then **F1** to add a tile.
2. With the device field selected, pick the device with **INC** and **DEC**, or click it.
3. Press **>** to move to the value the tile shows, and change it with **INC** and **DEC** if the tile did not pick the one you want.
4. Move on to the limits, type each one and press **ENT**.
5. Move to the alarm field and press **INC** to set it to "outside the limits".
6. Press **F4** to end the design.

**Result:** The tile shows the reading and its recent history, turns red when the reading leaves its limits, and puts an alarm in the alarm list until it is back.

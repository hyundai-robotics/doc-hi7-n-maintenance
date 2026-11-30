# 3.7.3. Wiring and Shielding

When installing and connecting the Hi7-N controller on-site, please review and implement the following recommended EMC countermeasures:<br>

* When installing the Hi7-N controller on-site, connect it to the nearest high-quality ground (one with low resistance capable of effectively discharging noise).<br>
* If the robot and Hi7-N controller are mounted on a pedestal (base stand), connect the pedestal to the ground.<br>
* Route external power and signal cables through metallic cable ducts or shielded conduits whenever possible, and ground both ends of the ducts and conduits.<br>
* Use shielded power cables whenever possible and connect the shield to the ground.<br>
* When mounting an end effector (such as a hand) to the robot arm tip, secure it using an insulating flange.<br>
* Install an additional isolation transformer (double-wound) between the distribution panel power supply and the Hi7-N controller whenever possible.<br>
* Install ferrite cores on power cables routed into the Hi7-N controller from the outside to implement EMC countermeasures.<br>
* When adding user DIO boards (BD681, BD682), install a ferrite core (2 turns) on the EtherCAT cable to implement EMC countermeasures.<br>

<br>
{% hint style="warning" %}
Always turn OFF the controller power before inspecting the controller wiring and shielding.<br>
{% endhint %}

# 3.7.2. Controller Grounding Inspection

The Hi7-N controller has completed factory acceptance inspection prior to shipment.<br> However, to prepare for unexpected issues during transport and installation, an internal grounding inspection of the controller may be required upon installation. For the internal grounding inspection, please check the following items:<br>

* Inspection of Protective Earth (PE) Cable and Ground Busbar Fastening<br>
Inspect the internal ground wires of the controller in the following sequence (Ground wire color: green/yellow striped)<br>
1) Unfastened Connections: Check for any disconnected points caused by assembly omissions or improper workmanship.<br>
2) Corrosion and Condition: Check the ground terminals and ground busbar for corrosion or foreign substance contamination.<br>
3) Insulating Paint Removal: Verify that the paint coating on the ground busbar and frame fastening areas has been completely removed to expose the bare metal surface.<br>
4) Tightening Torque: Check for loose bolts and tighten them securely to the specified torque.<br>
* Inspection of Shielded Cable Jacket and Shielding Condition<br>
Visually inspect major signal and communication cables (such as the T/P cable, EtherCAT communication cables, and encoder cables) for jacket damage, tears, or kinks.<br>
* Grounding Status by Board in the Hi7-N Controller<br>
The table below shows the grounding status by board in the Hi7-N controller. Please refer to it during the grounding inspection.<br>
<br>
<table style="border-collapse: collapse; width: 100%; margin-top: 10px;">
  <caption style="caption-side: top; text-align: left; padding-bottom: 0; margin-bottom: 0;">
    Hi7-N Controller Grounding by Board
  </caption>
<thead>
  <tr>
    <th><strong>Board Name</strong></th>
    <th><strong>FG(frame-ground)</strong></th>
    <th><strong>SG(shield-ground, RJ45)</strong></th>
    <th><strong>DG(Digital-ground, Board)</strong></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Main(DMS-FG70)</td>
    <td colspan="3" style="text-align: center;">FG = SG = DG</td>
  </tr>
  <tr>
    <td>BD642</td>
    <td colspan="2" style="text-align: center;">FG = SG</td>
    <td colspan="1" style="text-align: center;">DG</td>
  </tr>
  <tr>
    <td>BD681</td>
    <td colspan="2" style="text-align: center;">FG = SG</td>
    <td colspan="1" style="text-align: center;">DG</td>
  </tr>
  <tr>
    <td>BD671</td>
    <td colspan="2" style="text-align: center;">FG = SG</td>
    <td colspan="1" style="text-align: center;">DG</td>
  </tr>
  <tr>
    <td>BD6C3</td>
    <td colspan="1" style="text-align: center;">FG</td>
    <td colspan="1" style="text-align: center;">None</td>
    <td colspan="1" style="text-align: center;">DG</td>
  </tr>
</tbody>
</table>
<br>
{% hint style="warning" %}
When inspecting the internal grounding of the controller, be sure to turn the controller power OFF before checking.<br>
{% endhint %}


# 3.7.2. 제어기 접지 점검

당사 Hi7-N 제어기는 출하 전 검수 검사를 완료한 제품입니다. 하지만 운송 및 설치 과정에서 발생할 수 있는 예기치 못한 상황에 대비하여, 설치 시 제어기 내부 접지 점검이 필요할 수 있습니다. 내부 접지 점검 시 아래 항목을 확인해 주시기 바랍니다.<br>

* 접지(PE) 케이블 및 접지 바 결착 상태 점검<br>
제어기 내부의 접지 와이어 상태를 아래 순서에 따라 점검해 주시기 바랍니다(접지선: 녹색/노란색 혼용선).<br>
1) 미 체결 여부: 조립 누락 또는 작업 미숙으로 인한 미 연결 부위가 있는지 확인합니다.<br>
2) 부식 및 상태: 접지 단자 및 접지 바의 부식, 이물질 오염 여부 확인합니다.<br>
3) 절연 도막 제거: 접지 바 및 프레임 결착 부위의 도장(페인트) 도막이 완벽히 제거되어 금속 면이 노출되어 있는지 확인합니다.<br>
4) 체결 토크: 볼트 풀림 유무를 확인하고 규정 토크로 단단히 체결합니다.<br>

* 차폐 케이블 피복 및 차폐 상태 점검<br>
주요 신호 및 통신 케이블(T/P 케이블, EtherCAT 통신선, 엔코더 케이블 등)의 피복 손상, 찢어짐, 꺾임 유무를 육안으로 점검하시기 바랍니다.<br>

* Hi7-N 제어기 보드별 접지 현황<br>
아래 표는 Hi7-N 제어기 보드별 접지 현황을 보여주고 있습니다. 접지 점검 시, 참조하시기 바랍니다.
<br>
<br>

<table style="border-collapse: collapse; width: 100%; margin-top: 10px;">
  <caption style="caption-side: top; text-align: left; padding-bottom: 0; margin-bottom: 0;">
    Hi7-N 제어기 보드별 접지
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
제어기 내부 접지 점검 시, 반드시 제어기 전원을 OFF한 상태에서 확인하시기 바랍니다.
{% endhint %}


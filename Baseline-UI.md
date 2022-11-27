# Baseline UI

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#overview">Overview</a></li>
    <li><a href="#ui-button">UI Button</a></li>
  </ol>
</details>

## Overview
**Baseline UI**는 커스텀 UI 컴포넌트로 **Preset**과 **Event** 기반으로 동작한다. Preset 활용을 통해 재활용성을 높이고 손쉬운 수정이 가능하다.

페키지와 함께 제공되는 베이스라인 UI 컴포넌트는 다음과 같다.
- UI Button
- UI Panel
- UI Slot
- UI Knob

### Interaction States
`BasePointerInteractable`를 상속받는 모든 베이스라인 UI 컴포넌트는 다음 상태들을 기준으로 동작하게 된다. 

<table>
<tr><th>State</th>
<th>Description</th>
<th>Event</th></tr>

<tr><td>Default</td>
<td>포인터 인터렉션이 없는 기본 상태. </td>
<td><tt>OnDefault</tt></td></tr>

<tr><td>Hovered</td>
<td>포인터가 호버된 상태.</td>
<td><tt>OnHovered</tt></td></tr>

<tr><td>Pressed</td>
<td>포인터가 누르고 있는 상태. </td>
<td><tt>OnPressed</tt></td></tr>

<tr><td>Selected</td>
<td>포인터가 선택을한 상태.  </td>
<td><tt>OnSelected</tt></td></tr>

<tr><td>Interactive</td>
<td>인터렉션을 활성화한 상태. 일정시간이 지나면 Default 상태로 바뀐다. </td>
<td><tt>OnInteractive</tt></td></tr>

<tr><td>Non Interactive</td>
<td>인터렉션이 비활성화된 상태. 모든 포인터 이터렉션은 무시된다. Interactive 상태가 호출되기 전까지 계속 유지된다.</td>
<td><tt>OnNonInteractive</tt></td></tr>

<tr><td>Show</td>
<td>UI가 화면에 보여지는 상태. 일정시간이 지나면 Default 상태로 바뀐다.</td>
<td><tt>OnShow</tt></td></tr>

<tr><td>Hide</td>
<td>UI가 화면에서 사라지는 상태. Show 상태가 호출되기 전까지 계속 유지된다.</td>
<td><tt>OnHide</tt></td></tr>
</table>

### Features
각 기능들은 설정된 UI 타겟의 인터렉션 상태에 따라 기능을 실행한다.

<table>
<tr><th>Feature</th>
<th>Description</th>

<tr><td>UI Color Feature</td>
<td>UI 타겟의 Interaction State에 따라 Preset에 정해진 색으로 바꾼다.</td>

<tr><td>UI Audio Feature</td>
<td>Preset에 정해진 오디오 클립을 재생한다.</td>

<tr><td>UI Sprite Feature</td>
<td>Image 컴포넌트가 있는 UI만 사용할 수 있고 Preset에 정해진 Sprite로 교체한다.</td>

<tr><td>UI Scale Feature</td>
<td>UI 타겟의 스케일을 Preset에 정해진 크기로 바꾼다.</td>

<tr><td>UI Animation Feature</td>
<td>UI 타겟의 Animator를 Interaction State에 따라 애니메이션을 재생한다.</td>

<tr><td>UI Drag Feature</td>
<td>UI 타겟의 드래그 기능을 활성화 시켜준다.</td>
</table>

## UI Button

## UI Panel

## UI Slot

## UI Knob
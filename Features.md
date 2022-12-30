# Features

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#baseline-ui">Baseline UI</a></li>
  </ol>
</details>

<br />

# Baseline UI

## Overview
**Baseline UI**는 커스텀 UI 컴포넌트로 **Preset**과 **Event** 기반으로 동작한다. Preset을 사용해 재활용성을 높이고 손쉬운 수정이 가능하다.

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

## UI Components

### UI Button
`UIButton` 컴포넌트는 버튼 최상단에 위치해야됨. Button Object를 설정하고 원하는 버튼 타입을 설정한다.\
사용하는 UI Feature가 있다면 레퍼런스를 참조한다.

<img width="615" alt="Screenshot 2022-11-28 at 10 09 31 AM" src="https://user-images.githubusercontent.com/32338791/204171457-474a52bd-7ff5-4bc9-a559-e2dc47490f77.png">


## UI Panel
In progress...

<img width="619" alt="Screenshot 2022-11-28 at 1 11 27 PM" src="https://user-images.githubusercontent.com/32338791/204192531-c25faf67-bba5-4224-b16b-61cc65f31cd9.png">


# UI Features

## UI Color Feature
UI의 Interaction State에 따라 Preset에 정해진 색으로 바꿔주는 기능.\
Graphic 타겟을 설정하고 미리 만들어진 Preset을 설정한다. Graphic 타겟은 여러개를 설정할 수 있다.

<img width="620" alt="Screenshot 2022-11-28 at 10 13 58 AM" src="https://user-images.githubusercontent.com/32338791/204172347-44b47e30-52f5-47d8-8108-537d8880e472.png">

### Preset
Interaction State에 해당하는 타겟 컬러를 설정한다. 기본적으로 Default 상태는 필요로한다.

<img width="629" alt="Screenshot 2022-11-28 at 10 15 40 AM" src="https://user-images.githubusercontent.com/32338791/204192622-9323608b-0800-40f2-a501-e194a76afb22.png">

## UI Sprite Feature
Interaction State에 따라 Sprite를 스왑해주는 기능. Image 컴포넌트가 있는 UI만 사용할 수 있다.

<img width="622" alt="Screenshot 2022-11-28 at 10 28 12 AM" src="https://user-images.githubusercontent.com/32338791/204172956-a2931e69-1584-46d3-a86e-16aefff97d4e.png">

### Preset
<img width="629" alt="Screenshot 2022-11-28 at 1 20 24 PM" src="https://user-images.githubusercontent.com/32338791/204193466-18abc10f-ab12-4370-a60f-190cb30929fd.png">


## UI Audio Feature
Interaction State에 해당하는 AudioClip을 재생 해주는 기능.

<img width="622" alt="Screenshot 2022-11-28 at 10 27 27 AM" src="https://user-images.githubusercontent.com/32338791/204172945-228fef7e-ba7a-46bb-af43-7592e0b9b441.png">

### Preset
<img width="629" alt="Screenshot 2022-11-28 at 1 19 46 PM" src="https://user-images.githubusercontent.com/32338791/204193545-2f3bf293-5e4f-4cf3-a5ca-cc7b9bb70e98.png">


## UI Animation Feature
Interaction State에 해당하는 Animation을 플레이 해주는 기능.

<img width="622" alt="Screenshot 2022-11-28 at 10 27 07 AM" src="https://user-images.githubusercontent.com/32338791/204172916-ac4d63ed-888c-4661-a549-eee2870a569a.png">

### Preset
<img width="629" alt="Screenshot 2022-11-28 at 10 16 52 AM" src="https://user-images.githubusercontent.com/32338791/204192984-b048557b-5150-4a98-8a90-1ff307f0af33.png">


## UI Drag Feature
UI 타겟의 드래그 기능을 활성화 시켜주는 기능.

<img width="628" alt="Screenshot 2022-11-28 at 10 25 32 AM" src="https://user-images.githubusercontent.com/32338791/204172641-5d724937-6e02-4480-9316-b8ee07f25f77.png">

### Preset
<img width="628" alt="Screenshot 2022-11-28 at 1 20 11 PM" src="https://user-images.githubusercontent.com/32338791/204193591-2d3e2db1-3aa1-4bcf-ba07-0601aa18ea09.png">



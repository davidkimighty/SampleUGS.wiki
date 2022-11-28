# Overview
**Baseline UI**는 커스텀 UI 컴포넌트로 **Preset**과 **Event** 기반으로 동작한다. Preset을 사용해 재활용성을 높이고 손쉬운 수정이 가능하다.

## Interaction States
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

# UI Components

## UI Button
<img width="615" alt="Screenshot 2022-11-28 at 10 09 31 AM" src="https://user-images.githubusercontent.com/32338791/204171457-474a52bd-7ff5-4bc9-a559-e2dc47490f77.png">

## UI Panel
In progress...

# UI Features

## UI Color Feature
UI 타겟의 Interaction State에 따라 Preset에 정해진 색으로 바꾼다.

<img width="620" alt="Screenshot 2022-11-28 at 10 13 58 AM" src="https://user-images.githubusercontent.com/32338791/204172347-44b47e30-52f5-47d8-8108-537d8880e472.png">


## UI Sprite Feature
Image 컴포넌트가 있는 UI만 사용할 수 있고 Preset에 정해진 Sprite로 교체한다.

<img width="622" alt="Screenshot 2022-11-28 at 10 28 12 AM" src="https://user-images.githubusercontent.com/32338791/204172956-a2931e69-1584-46d3-a86e-16aefff97d4e.png">


## UI Audio Feature
Preset에 정해진 오디오 클립을 재생한다.

<img width="622" alt="Screenshot 2022-11-28 at 10 27 27 AM" src="https://user-images.githubusercontent.com/32338791/204172945-228fef7e-ba7a-46bb-af43-7592e0b9b441.png">


## UI Animation Feature
UI 타겟의 Animator를 Interaction State에 따라 애니메이션을 재생한다.

<img width="622" alt="Screenshot 2022-11-28 at 10 27 07 AM" src="https://user-images.githubusercontent.com/32338791/204172916-ac4d63ed-888c-4661-a549-eee2870a569a.png">


## UI Drag Feature
UI 타겟의 드래그 기능을 활성화 시켜준다.

<img width="628" alt="Screenshot 2022-11-28 at 10 25 32 AM" src="https://user-images.githubusercontent.com/32338791/204172641-5d724937-6e02-4480-9316-b8ee07f25f77.png">

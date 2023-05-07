# 사용자 위치 오버레이 UI

![사용자 위치 오버레이 UI](https://user-images.githubusercontent.com/35060252/236690354-47b6048f-3e11-4907-8faf-a00e97b4b3c0.png)

### 위치 오버레이 **이미지**

[icon](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29icon) 속성을 이용해서 위치 오버레이의 아이콘을 변경할 수 있습니다. 아이콘을 지정하려면 먼저 [NMFOverlayImage](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFOverlayImage.html) 객체를 만들어야 합니다. `NMFOverlayImage`는 오버레이에서 사용할 수 있는 비트맵 이미지를 나타내는 클래스로, 팩토리 메서드를 이용해 에셋, `UIImage`, `NSBundle`, 뷰 등으로부터 인스턴스를 생성할 수 있습니다.

다음은 위치 오버레이에 아이콘을 지정하는 예제입니다.

```swift
locationOverlay.icon = NMFOverlayImage(name: "location_overlay_icon")
```

다음 그림은 위치 오버레이에 아이콘을 지정한 결과입니다.

![https://navermaps.github.io/ios-map-sdk/assets/5-5-set-icon.png](https://navermaps.github.io/ios-map-sdk/assets/5-5-set-icon.png)

### 위치 오버레이 **보조 아이콘**

보조 아이콘은 주 아이콘의 뒤에 위치하는 추가적인 아이콘입니다. 주 아이콘과 별개로 이미지, 크기, 앵커를 지정할 수 있습니다. 보조 아이콘은 이벤트를 받지 못하므로 부가적인 정보를 표현하는 데 적합합니다.

보조 아이콘의 속성명은 주 아이콘과 대부분 동일하나 [subIcon](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29subIcon), [subIconWidth](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29subIconWidth), [subIconHeight](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29subIconHeight), [subAnchor](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29subAnchor)와 같이 sub로 시작합니다. `subIcon`을 `nil`로 지정하면 보조 아이콘이 나타나지 않습니다.

다음은 위치 오버레이에 보조 아이콘을 지정하는 예제입니다.

```swift
locationOverlay.subIcon = NMFOverlayImage(name: "location_overlay_sub_icon")
locationOverlay.subIconWidth = 40
locationOverlay.subIconHeight = 20
locationOverlay.subAnchor = CGPoint(x: 0.5, y: 1)
```

다음 그림은 위치 오버레이에 보조 아이콘을 지정한 결과입니다.

![https://navermaps.github.io/ios-map-sdk/assets/5-5-sub-icon.png](https://navermaps.github.io/ios-map-sdk/assets/5-5-sub-icon.png)

---

# 사용자 위치 원 반경 UI

![사용자 위치 원 반경 UI](https://user-images.githubusercontent.com/35060252/236690529-7c747597-597e-46dd-9a35-3781e1319d12.png)

## **원**

위치 오버레이에는 강조 효과를 위한 원을 추가할 수 있습니다. 원은 보조 아이콘의 뒤에 그려지며, 크기와 색상, 테두리를 지정할 수 있습니다.

### 원 **크기**

[circleRadius](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29circleRadius) 속성을 사용하면 원의 반경을 지정할 수 있습니다. 반경을 `0`으로 지정하면 원이 나타나지 않습니다. 반경의 단위는 pt이므로, 위치 정확도와 같은 정보를 표현하고자 할 때는 지리적인 크기를 나타내는 오버레이인 [NMFCircleOverlay](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFCircleOverlay.html)를 사용해야 합니다.

다음은 위치 오버레이의 원 반지름을 50pt로 지정하는 예제입니다.

```swift
locationOverlay.circleRadius = 50
```

다음 그림은 위치 오버레이의 원 반지름을 50pt로 지정한 결과입니다.

![https://navermaps.github.io/ios-map-sdk/assets/5-5-circle.png](https://navermaps.github.io/ios-map-sdk/assets/5-5-circle.png)

### 원 **색상**

[circleColor](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29circleColor) 속성을 지정하면 원의 색상을 변경할 수 있습니다.

다음은 위치 오버레이의 원 색상을 파란색으로 지정하는 예제입니다.

```swift
locationOverlay.circleColor = UIColor.blue
```

다음 그림은 위치 오버레이의 원 색상을 파란색으로 지정한 결과입니다.

![https://navermaps.github.io/ios-map-sdk/assets/5-5-circle-color.png](https://navermaps.github.io/ios-map-sdk/assets/5-5-circle-color.png)

### 원 **테두리**

[circleOutlineWidth](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29circleOutlineWidth) 속성을 사용하면 원의 테두리 두께를 지정할 수 있습니다. 두께를 `0`으로 지정하면 테두리가 나타나지 않습니다.

다음은 위치 오버레이의 원 테두리 두께를 10pt로 지정하는 예제입니다.

```swift
locationOverlay.circleOutlineWidth = 10
```

다음 그림은 위치 오버레이의 원 테두리 두께를 10pt로 지정한 결과입니다. 

![https://navermaps.github.io/ios-map-sdk/assets/5-5-circle-outline.png](https://navermaps.github.io/ios-map-sdk/assets/5-5-circle-outline.png)

### 원 **테두리 색상**

[circleOutlineColor](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFLocationOverlay.html#/c%3Aobjc%28cs%29NMFLocationOverlay%28py%29circleOutlineColor) 속성을 이용해서 원의 테두리 색상을 지정할 수 있습니다.

다음은 위치 오버레이의 원 테두리 색상을 녹색으로 지정하는 예제입니다.

```swift
locationOverlay.CircleOutlineColor = UIColor.green
```

다음 그림은 위치 오버레이의 원 테두리 색상을 녹색으로 지정한 결과입니다.

![https://navermaps.github.io/ios-map-sdk/assets/5-5-circle-outline-color.png](https://navermaps.github.io/ios-map-sdk/assets/5-5-circle-outline-color.png)

---

# **드랍된** 음악 마커

![드랍된 음악 마커1](https://user-images.githubusercontent.com/35060252/236690556-de15bf95-e011-430a-a120-97e5ae55a0b6.png)
![드랍된 음악 마커2](https://user-images.githubusercontent.com/35060252/236690560-c39daf00-7ea7-4745-a4d0-8539375512c5.png)

### 마커 **이미지**

[iconImage](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFMarker.html#/c%3Aobjc%28cs%29NMFMarker%28py%29iconImage) 속성을 지정해 아이콘을 변경할 수 있습니다. 아이콘을 지정하려면 먼저 [NMFOverlayImage](https://navermaps.github.io/ios-map-sdk/reference/Classes/NMFOverlayImage.html) 객체를 만들어야 합니다. `NMFOverlayImage`는 오버레이에서 사용할 수 있는 비트맵 이미지를 나타내는 클래스로, 팩토리 메서드를 이용해 에셋, `UIImage`, 뷰 등으로부터 인스턴스를 생성할 수 있습니다.

다음은 마커에 아이콘을 지정하는 예제입니다.

```swift
marker.iconImage = NMFOverlayImage(name: "marker_icon")
```

다음 그림은 마커에 아이콘을 지정한 결과입니다.

![https://navermaps.github.io/ios-map-sdk/assets/5-2-change-icon.png](https://navermaps.github.io/ios-map-sdk/assets/5-2-change-icon.png)

참고: https://navermaps.github.io/ios-map-sdk

## kakao api 사용하기 

https://apis.map.kakao.com/web/guide/

https://developers.kakao.com/

1. 어플리케이션 만들고 

2. 만든 어플리케이션은 

<img width="506" alt="스크린샷 2024-05-10 오후 2 23 23" src="https://github.com/firsthandcraft/roix/assets/97497153/82b0783a-ac69-4e01-b34b-6db06f616fc5">

3. 거기에서 appkey 자바스크립트로 

```
<script type="text/javascript" src="//dapi.kakao.com/v2/maps/sdk.js?appkey=발급받은 APP KEY를 넣으시면 됩니다."></script>
```

4. 가이드 대로 코드 쓰기
```
$(document).ready(function(){
    
    var mapContainer = document.getElementById('map'), // 지도를 표시할 div 
    mapOption = { 
        center: new kakao.maps.LatLng(37.587955414460744, 126.6357070464901 ), // 지도의 중심좌표
        level: 3 // 지도의 확대 레벨
    };

    var map = new kakao.maps.Map(mapContainer, mapOption);

    // 마커가 표시될 위치입니다 
    var markerPosition  = new kakao.maps.LatLng(37.587955414460744, 126.6357070464901 ); 

    // 마커를 생성합니다
    var marker = new kakao.maps.Marker({
        position: markerPosition
    });

    // 마커가 지도 위에 표시되도록 설정합니다
    marker.setMap(map);

    var iwContent = 
    '<div class="wrap">' + 
            '    <div class="info">' + 
            '        <div class="title">' + 
            '            로익스' + 
            '            <div class="close" onclick="closeOverlay()" title="닫기"></div>' + 
            '        </div>' + 
            '        <div class="body">' + 
            '            <div class="desc">' + 
            '                <div class="ellipsis">인천 서구 원당대로301번길 2 공장</div>' + 
            '                <div class="jibun ellipsis">왕길동 596-1 2층 202호</div>' + 
            '                <div><a href="https://place.map.kakao.com/m/24849673" target="_blank" class="link">자세히보기</a></div>' + 
            '            </div>' + 
            '        </div>' + 
            '    </div>' +    
            '</div>';
    
    //'<div id="wrap" > <br><a href="" style="color:blue" target="_blank"></a></div>', // 인포윈도우에 표출될 내용으로 HTML 문자열이나 document element가 가능합니다
        iwPosition = new kakao.maps.LatLng(33.450701, 126.570667); //인포윈도우 표시 위치입니다

    // 인포윈도우를 생성합니다
    var infowindow = new kakao.maps.InfoWindow({
        position : iwPosition, 
        content : iwContent 
    });
    
    // 마커 위에 인포윈도우를 표시합니다. 두번째 파라미터인 marker를 넣어주지 않으면 지도 위에 표시됩니다
    infowindow.open(map, marker); 
    
    
});
```

5. 위도 경도 찾기
http://map.esran.com/

6. 플랫폼 등록하기 

<img width="1444" alt="스크린샷 2024-05-10 오후 2 32 56" src="https://github.com/firsthandcraft/roix/assets/97497153/b0f5497f-14f9-4694-8a45-32a795e74f85">




##  Execute  

1. 안드로이드 스튜디오에서 빌드 후 Genymotion 에뮬레이터에서 위치 권한 허용
2. `python gpsTest.py`
> gpxpy 라이브러리 설치 필요  
> `pip install gpxpy`


#### Set speed


> gpsTest.py `speed`값 수정  
```
""" Convert 100km/hour in meter/second"""
speed = (20 * 1000) / 3600
```

#### Custom route 
> `gpsScript/testRoute.gpx` 수정

## Reference 
 - [Simulate GPS Movements Using GMTool & Genymotion Shell](https://www.genymotion.com/blog/simulate-gps-movements/)

- [gpx file](http://www.durunubi.kr/u/mobility/list.do?board_cd=B012&menu_div=walk)
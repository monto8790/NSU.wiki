Ultrasonic sensor와 Tas 연동
==
GPIO 핀 활용하여 Ultrasonic sensor 연결하기
--

### GPIO 핀 테이블

<img src="https://github.com/monto8790/NSU/blob/master/img/gpiopintable.png" width="300" height="350">
</img>

<br></br>
--
### Ultrasonic sensor (초음파 센서)

<img src="https://github.com/monto8790/NSU/blob/master/img/ultrasonicsnesor1.png" width="200" height="200">
</img>

* 초음파 센서는 초음파를 보내서 반사되어 오는 시간을 측정하여 거리를 계산함 
* 초음파 센서는 4개의 핀(VCC, Triger, Echo, GND)이 있음 
* 위에 첨부한 GPIO 핀사진에 NAME(BCM)에 표시된 핀의 이름을 참고하면 됨 
* VCC는 5v핀에 연결하고, GND는 GND 핀에 연결함 
* Triger 핀과 Echo 핀은 GPIO 핀 (BCM : Triger-24, Echo-23)에 연결함
#### Ultrasonic sensor 소스코드
* TAS 디렉토리에서 sudo nano ./ultra.py를 통해 ultrasonic sensor 동작시키기 위한 코드 작성함
* python ./ultra.py을 입력하여 동작을 확인함


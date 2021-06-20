# Hardware
- USB 연결
    - 현상

        boot loader usb 연결은 되지만 firmware가 정상동작하는 것으로 보이지 않는다.
        
        boot loader usb연결이 항상 성공하지 않는다.

    - 해결
        usb socket 솔더링을 리터치 한다

    - 확인 방법

        uf2 file을 다운로드 하면, 보드상의 파란 led가 2초 이상 빠르게 점멸한 후 reset해야 한다. 이 점멸시간이 바이너리 전송과 flashing 시간으로 보인다.

        연결이 불안하면 1초도 안되는 시간 내에 reset 된다.

- USB logging
    
    debugging을 위해 log message를 USB로 출력하도록 함.

    - build config
  
        app/prj.conf 에 다음 라인 추가해서 빌드한다,
        
        CONFIG_ZMK_USB_LOGGING=y

    - 장치 등록 확인

        os별로 terminal program을 사용해 serial port device가 추가된 것을 확인한다.

        ex) linux, /dev/ttyACM0

    - 로그 연결
      
        터미널 프로그램으로 serial port device를 열어 로그를 확인한다.

        ex) sudo tio /dev/ttyACM0

- key scan
    - 현상

        row2의 key들이 전혀 스캔되지 않음.

    - 해결

        row2에 해당하는 nrf52840의 핀을 확인하고, 다시 솔더링 함.

- Bluetooth device profile 제거

    - 현상: 

        nice nano는 5개까지 프로파일을 지원한다.

        한번 연결됐던 프로파일을 이용해 페어링을 시도하면 아래 에러 메세지가 로깅된다.

        err> zmk: Security failed: ...

    - 해결

        키맵에서 BT profile을 삭제하는 키를 확인해, 해당 프로파일을 삭제한다.

- 좌우 corne split 연결
    - 현상

        왼쪽 split이 메인 역할을 하고, 오른쪽 split이 왼쪽 split에 BLE로 붙어야 하는데,
        오른쪽 split의 로그를 보면 security error가 보이면, 왼쪽 split과 연결이 되지 않는다.

    - 해결

        오른쪽 split의 BLE pairing profile에 이미 연결된 profile이 있기때문에 인증에러가 발생한다.

        오른쪽 split에는 기본으로 BLE Clear key가 없으므로, 왼쪽 split 펌웨어를 올려 5개 profile 모두를 지워준다.

        zmk clear image도 있다고 하는데 (https://github.com/tesigners/zmk/blob/tesigners-zmk/docs/docs/troubleshooting.md#split-keyboard-halves-unable-to-pair), 로컬빌드에서는 만들어지는 것은 아닌것 같다.

        오른쪽 split의 키맵에서 BLE Clear 를 매핑하는 방법도 있겠으나, 다시 키맵을 원복해야하므로 추천하지는 않는다.

    - 해결2
        
        위의 방법뿐만 아니라 settings-reset image로도 BLE security 문제가 해결되지 않을 수가 있다.

        이 때는 JLink를 이용해 internal flash를 지우고, bootloader부터 다시 flash해야한다.

- 오른쪽 split의 EXT_POWER, RGB control 

    - 현상

        key map에 ext_power toggle, rgb_ug toggle을 정의한 후 해당 기능을 사용하면

        왼쪽 split만 해당 기능이 동작한다. 오른쪽 split은 전혀 동작하지 않는다.

        오른쪽 키맵에도 추가해봤지만, 여전히 동작하지 않는다.

    - 중간 결론 (2021.06.15)

        behavior event는 central device인 left split으로만 간다. 

        그 이벤트 핸들러에서는 자신의 ext_power control api만 호출하고 있다.

        right split이 이 event를 bluetooth로 받아야만 해당 동작을 수행할 수 있는데, 이 이벤트가 전달되는 것으로 보이지 않는다.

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

        os별로 terminal program을 사용해 serial port device가
- key scan
    - 현상

        row2의 key들이 전혀 스캔되지 않음.

    - 해결

        row2에 해당하는 nrf52840의 핀을 확인하고, 다시 솔더링 함.

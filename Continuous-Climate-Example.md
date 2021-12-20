I primarily made this integration so I could leave my car warm at playgrounds, this is the script that I use in combination with this integration to make that happen in case anybody else want to do the same.

add to configuration.yaml
```
input_boolean:
  car_climate_continuous:
    name: Car Climate Continuous
```

add to scripts.yaml
```
car_climate_continuous:
  alias: 'car: climate continuous'
  sequence:
  - service: script.car_climate
  - service: script.turn_on
    target:
      entity_id: script.car_climate_waiting
  mode: single
car_climate_waiting:
  alias: 'car: climate waiting'
  sequence:
  - wait_for_trigger:
    - type: not_powered
      platform: device
      device_id: 560296fa6d0bd70adcccdd36329f0238
      entity_id: binary_sensor.niro_ev_hvac
      domain: binary_sensor
    timeout: '25:00'
  - choose:
    - conditions:
      - condition: state
        entity_id: input_boolean.car_climate_continuous
        state: 'off'
      sequence:
      - service: notify.mobile_app_brendan_phone
        data:
          message: climate stopping! input boolean off
    - conditions:
      - type: is_powered
        condition: device
        device_id: 560296fa6d0bd70adcccdd36329f0238
        entity_id: binary_sensor.niro_ev_engine
        domain: binary_sensor
      sequence:
      - service: notify.mobile_app_brendan_phone
        data:
          message: climate stopping! car started
      - service: input_boolean.turn_off
        target:
          entity_id: input_boolean.car_climate_continuous
    default:
    - service: script.turn_on
      target:
        entity_id: script.car_climate_continuous
    - service: notify.mobile_app_brendan_phone
      data:
        message: restarting climate control!
  mode: single
car_climate:
  alias: Car Climate
  sequence:
  - choose:
    - conditions:
      - condition: device
        device_id: 560296fa6d0bd70adcccdd36329f0238
        domain: lock
        entity_id: lock.niro_ev_door_lock
        type: is_unlocked
      sequence:
      - service: lock.lock
        target:
          entity_id: lock.niro_ev_door_lock
      - wait_for_trigger:
        - platform: device
          device_id: 560296fa6d0bd70adcccdd36329f0238
          domain: lock
          entity_id: lock.niro_ev_door_lock
          type: locked
        timeout: 05:00
    default: []
  - service: ha_kia_hyundai.start_climate
    data:
      temperature: '76'
      heating: true
  - wait_for_trigger:
    - type: powered
      platform: device
      device_id: 560296fa6d0bd70adcccdd36329f0238
      entity_id: binary_sensor.niro_ev_hvac
      domain: binary_sensor
    timeout: '5:00'
  - choose:
    - conditions:
      - type: is_powered
        condition: device
        device_id: 560296fa6d0bd70adcccdd36329f0238
        entity_id: binary_sensor.niro_ev_hvac
        domain: binary_sensor
      sequence:
      - service: notify.mobile_app_brendan_phone
        data:
          message: climate started!
    default:
    - service: notify.mobile_app_brendan_phone
      data:
        message: climate start FAILED!
  mode: single
```

automations.yaml
```
- id: '1639360378464'
  alias: 'car: climate continuous'
  description: ''
  trigger:
  - platform: state
    entity_id: input_boolean.car_climate_continuous
    from: 'off'
    to: 'on'
  condition: []
  action:
  - service: script.car_climate_continuous
  mode: single
- id: '1639761512106'
  alias: 'car: climate continuous off'
  description: ''
  trigger:
  - platform: state
    entity_id: binary_sensor.niro_ev_engine
    from: 'off'
    to: 'on'
  condition: []
  action:
  - service: input_boolean.turn_off
    target:
      entity_id: input_boolean.car_climate_continuous
  mode: single
```

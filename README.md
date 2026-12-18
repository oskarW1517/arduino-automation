# Arduino Home Automation - two small builds

Two Arduino Uno projects built at home, kept here as clean code.

## doniczka - automatic plant watering

Waters two flower pots from soil-moisture sensors. Each analog sensor
drives a relay that runs a pump for a fixed burst when the soil reads
dry (value above a threshold), then the loop sleeps for an hour.

## roleta - automatic blinds

Opens and closes a blind with a stepper motor (CheapStepper library)
based on a light-intensity sensor, with a button and a lock position.

## Hardware

- Arduino Uno
- 2x soil-moisture sensor, relay + small water pump
- light sensor, stepper motor with CheapStepper driver, push button

## Notes

- Requires the CheapStepper library (not vendored here; fetch it from
  its repository)
- The .ino comments are in Polish

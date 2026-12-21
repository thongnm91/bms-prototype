# bms-prototype

I want to challenge myself by building a smart battery charger from scratch. This will allow me to apply what I’ve learned about embedded systems while also solving the problem of charging AA/AAA batteries at home.

## Discription

* In this project I make a battery management system to control charge and discharge for a series of batteries.
* It help to protect battery from over voltage, over current during charging or discharging to help battery last longer.
* It can be monitored and controlled by industry protocol Modbus RTU.
* **Advances**:
  * Active cell balancing.
  * Measure cell internal resistance.
  * CI/CD piplines with HIL for testing environment.  

## Hardware design

### Schematic

### Circuit Description

* Two N-MOSFETs connected in a common-drain configuration help control bidirectional charging and discharging.
* A 1 MΩ resistor between the gate and source keeps Vgate equal to Vsource when the gate drive is opening.
  * This is important because when discharging stops (gate drive open), the source voltage of N-MOSFET_1 is still -4.8 V.
    * If Vgate = 0 V, Vgate - Vsource = +4.8 V, which can turn the MOSFET on and allow the battery to keep discharging.
    * If Vgate = -4.8 V, Vgate - Vsource = 0 V, so the MOSFET stays off and discharging stops.
  * A pull-up resistor should have a high resistance value to limit current draw when pulled low and minimize loading on the line.

![stop-discharging-schematic](/img/2026-12-21_114528.png)



 

### BOM

### Simulation

[Simulation link](https://falstad.com/circuit/circuitjs.html?ctz=DwYwlgTgBAZgvAIgIwKgFwM6IAwDpsEECsqYIiAzABwBMuA7AGw1G1IAsFAnF9o+6hAAjREXqoADiISdUANwijUAW0yiApgFokKAHwAoKFGAA1AIYQASmbAAbKAA9EmojSpQa7bFBduoSLhpUeGRGVAB3EPFYRQQiXDCoZTMHOVEE1Aw0RBMAe1s0MwBzdQQAegMjYGgnBE12dncWRh8kP2bgnFRYogJyyuNwx2cGpq8fUY8iRJDsfsNjIuG6tqbp1vaqKk6EOYqF4CHa+saplpP3CgoZrv2qjGX6gihG700KGm9XnbmoCUQUHdBo9JldzqCqAJYLcBocQadXhNnt9obt5lUjs4AjQoGDWkxcdcfujjMplFAAHbKRDKXIYGDqNC0gAm6lsLmJUDk2WQuBIUCE6hw+CCUAw0hQUGZGAAnl0BcyAaghDzfuLFcgScAYI8kIxvEQGq02lBDVDZipcjS6QymblWeySEC4ccdDj2Hrje7GsTnUtXSaxOc3abAr7YZiVib2Fxg4G3OGDjrXQSvG8Q2mdtsklaELT6YyWWyOc7I9oTXjyzjqOaYQcyx8vlQ3jRPC9m4mMbqCZW9d4wZ3gcdJpwcRd278LaXdfrCXHq0TUXsI7ro82vS9Y4OXVjAwSq6b9duyxD2BMEX0l1qTxe3iOPtualjU89tD3FxaoLEkIRCNfV967gHiiU4rimLRmq0s5msejytmeiKaPBpoNLBxzIZBb4QahV7TuhbaIchma4WBzhEa+SAvpOdZVA4jz0O62BEC8LzYNmn4YGAAKimgQoIAAcpoACyADyADKABiACiAAqAD6kogLmADEBAwDASClM6dHHAxppEBQLFENMnKcdxqC8YggmiZJslyaKSmIKp2DqZpWoPMcrhjHepyeNRaJ-EqzoAEJmGgvEQDKuqBHOPjNHOOwUN02DCtgSVfkgqVQiAmXIM2vwgGY-y7PghA0DwFWVVVXDRGAGC5OQJVcMqPKivVjV4FQ0xUFwRBcI07D0FQ-D0M1IVhRFUXoeslaNglqLpRAKUlWl3S5Xg2DZblSD5YIRWpYQo3VcdzVQHVDXCqdKqIG1F1NewjAUJwMYUAZtCQgI43heokWPHNs2QvNISLctG2Let+BbQCu1QIVxUbYQJlne1l0tTdmR3XggRXIE72MPQ2B6lwSVfZNf2A5WoIfpQyWpeDWWCNtMNwwdBABCd1XZudHW4FdrUYzzQ1iJ8xkE58jAcGNsI6c4FCEx4nxxfQzGtulHFccgPF8QAMrkZjMoIKlqRpWmwrkUDqBSlCJBgxXsYgDjpfDCADFUEhcvKGCNXQTqu8Y7tpAg6Ve6z2A1Yw0wsFqZS5AYwBlOAEAGEAA)

### PCB Design

## Firmware MCU

## About battery Ni-MH

* Voltage average 1.2V maintains stability 90% - 20% of the discharging cycle.


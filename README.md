# AI-Driven Energy Management for Fuel Cell Hybrid Electric Vehicles

### Technical Manual & Service Specification v0.1

**Author:** University of Technology of Belfort-Montbéliard (UTBM)
**Version:** 1.0
**Last updated:** 02 February 2026

---

# 1. Business Context & Definitions

This service focuses on the development of an AI-driven energy management solution for fuel cell hybrid electric vehicles (FCHEVs). The service optimises power allocation between the fuel cell and the battery by analysing vehicle operation, driving conditions, and energy demand. It is intended to support vehicle manufacturers, system integrators, and research organisations seeking to improve vehicle efficiency, reduce hydrogen consumption, and extend the lifetime of powertrain components.

Efficient energy management is a critical challenge for FCHEVs, as suboptimal power-split strategies can lead to:

* Excessive hydrogen usage
* Accelerated degradation of the fuel cell or battery
* Reduced driving range

By enabling adaptive and data-driven control strategies, the service improves vehicle performance and reliability across diverse driving scenarios and variable load conditions.

To address the sequential decision-making nature of energy management in FCHEVs, the service adopts a **reinforcement learning–based control framework**. The strategy formulates power allocation between the fuel cell and the battery as a decision process over time, enabling optimisation of vehicle efficiency and hydrogen consumption over complete driving cycles under given operating conditions.

---

## Key Terms

* **Fuel cell hybrid electric vehicle (FCHEV):**
  A vehicle combining a hydrogen fuel cell and an electrical energy storage system (battery) to supply power to the electric drivetrain.

* **Energy management strategy:**
  A control strategy that determines how power demand is shared between the fuel cell and the battery to meet driving requirements while optimising efficiency and durability.

* **Battery state of charge (SoC):**
  The available energy level of the battery expressed as a percentage of its total capacity.

* **Vehicle operating conditions:**
  Driving-related inputs such as vehicle speed, acceleration, road conditions, and traffic conditions.

* **Power demand:**
  Electrical power required by the drivetrain to satisfy driving conditions and auxiliary loads.

* **Optimised energy flow:**
  Outcome that minimizes hydrogen consumption and improves overall efficiency.

* **Driving Range Improvement:**
  Increase in distance travelled per refuelling event.

* **Reinforcement learning–based energy-management strategy:**
  A data-driven approach where power-split decisions are optimised through reinforcement learning while respecting system constraints.

---

# 1.1 Fuel-Cell Operator and Developer Context

This service is intended for research and development actors focusing on FCHEV optimisation. It supports the development and evaluation of intelligent energy-management strategies that optimise power distribution between the fuel cell and the battery.

### Objectives:

* Improve vehicle efficiency
* Reduce hydrogen consumption
* Extend powertrain lifetime
* Maintain reliable performance

### Practical Use

The service analyses:

* Vehicle speed
* Acceleration
* Power demand
* Fuel-cell state
* Battery SoC

At each instant, the AI determines optimal power sharing between the fuel cell and battery.

Outputs are evaluated against:

* Efficiency objectives
* Durability constraints

Persistent inefficiencies (e.g., high hydrogen consumption or unstable SoC) trigger further optimisation.

### Service Boundary

* Uses open-access datasets (e.g. Toyota Mirai)
* Provides:

  * Energy strategies
  * Performance indicators
  * Efficiency metrics
* Ensures:

  * Reproducibility
  * Versioning
  * Transparency

---

# 2. Problem Statement

The goal is to develop and evaluate an AI-based energy-management capability for FCHEVs.

### Key Objectives:

* Reduce hydrogen consumption
* Improve driving range
* Enhance powertrain efficiency

The service operates on vehicle-level data and produces:

* Power-split decisions
* Efficiency metrics
* Performance indicators

All outputs must be:

* Reproducible
* Traceable
* Consistent

### Target Variables:

* Hydrogen consumption
* Fuel-cell power usage
* Battery power usage
* Battery SoC evolution
* Vehicle energy efficiency

---

# 3. Data Description

The service uses open-access datasets (e.g. Toyota Mirai), providing time-series measurements of:

* Fuel cell behaviour
* Battery dynamics
* Drivetrain performance
* Auxiliary systems
* Driving conditions

---

# 3.1 Data Dictionary – Toyota Mirai Dataset

The following data dictionary describes the available variables.

| Variable | Variable name | Type | Measurement unit | Description | Allowed values / Examples |
|---|---|---|---|---|---|
| Time | `Time__s_RawFacilities` | Timestamp | s | Elapsed operating time since the start of the test. | 0 |
| Dyno speed | `Dyno_Spd__mph` | Numeric | mph | Vehicle speed measured by the dynamometer | 0 |
| Tractive force | `Dyno_TractiveForce__N` | Numeric | N | Tractive force on the dynamometer. | -8,56 |
| Load cell force | `Dyno_LoadCell__N` | Numeric | N | Force measured by the dynamometer’s load cell |  |
| Disatnce | `Distance__mi` | Numeric | mi | Accumulated driving distance | 0 |
| Cell temperature | `Cell_Temp__C` | Numeric | °C | Temperature of the fuel cell | 20,036 |
| Cell humidity | `Cell_RH__per` | Numeric | % | Relative humidity | 45 |
| Cell pressure | `Cell_Press__inHg` | Numeric | inHg | Internal pressure of the fuel cell | 28,937 |
| Main H₂ supply pressure | `GaseousFuel_MainSupply_Press__psi` | Numeric | psi | Pressure of the main hydrogen supply | 1360,359 |
| Vehicle H₂ delivery pressure | `GaseousFuel_VehDelivery_Press__psi` | Numeric | psi | Pressure of hydrogen at vehicle delivery line | 222,206 |
| Low flow (H₂) | `GaseousFuel_Low_Flow__gps` | Numeric | gps | Low hydrogen flow rate measurement. | 0 |
| Front tire temperature | `Tire_Front_Temp__C` | Numeric | °C | Temperature of front tires. | 28,862 |
| High flow (H₂) | `GaseousFuel_High_Flow__gps` | Numeric | gps | High hydrogen flow rate measurement | 0,002 |
| Drive trace schedule | `Drive_Trace_Schedule__mph` | Numeric | mph | Scheduled driving trace | 0 |
| Exhaust bag | `Exhaust_Bag` | Numeric | - | Presence of exhaust bag (container) | 0 |
| Radiator outlet air temperature | `Radiator_Air_Outlet_Temp__C` | Numeric | °C | Temperature of air leaving radiator | 32,448 |
| Engine bay temperature | `Engine_Bay_Temp__C` | Numeric | °C | Temperature inside the engine compartment | 30,789 |
| Cabin temperature | `Cabin_Temp__C` | Numeric | °C | Temperature inside vehicle cabin. | 25,057 |
| Upper vent temperature | `Cabin_Upper_Vent_Temp__C` | Numeric | °C | Air temperature at upper vents. | 25,256 |
| Lower vent temperature | `Cabin_Lower_Vent_Temp__C` | Numeric | °C | Air temperature at lower vents. | 25,011 |
| Solar array temperature | `Solar_Array_Ind_Temp__C` | Numeric | °C | Temperature of solar array | 21,85 |
| HV battery voltage | `HVBatt_Volt_Hioki_analog10hz__U1__V` | Numeric | V | High-voltage battery voltage (Hioki, 10 Hz). | -0,063 |
| HV battery current | `HVBatt_Curr_Hioki_analog10hz__I1__A` | Numeric | A | Current of high-voltage battery. | -0,07 |
| HV battery power | `HVBatt_Power_Hioki_analog10hz__P1__kW` | Numeric | kW | Power of high-voltage battery | -0,023 |
| FC output current | `FC_Out_Curr_Hioki_analog10hz__I2__A` | Numeric | A | Output current from fuel cell | -0,033 |
| FC output voltage | `FC_Out_Volt_Hioki_analog10hz__U2__V` | Numeric | V | Output voltage from fuel cell | -0,528 |
| FC output power | `FC_Out_Power_Hioki_analog10hz__P2__kW` | Numeric | kW | Fuel cell output power | -0,066 |
| H₂-water pump current | `Pumps_H2_Water_Curr_Hioki_analog10hz__I4__A` | Numeric | A | Current of hydrogen water pumps. | 0 |
| H₂-water pump power | `Pumps_H2_Water_Power_Hioki_analog10hz__P4__W` | Numeric | W | Power consumption of hydrogen/water pumps. | -3,91 |
| 12 V battery voltage | `12VBatt_Volt_Hioki_analog10hz__U5__V` | Numeric | V | 12 V auxiliary battery voltage. | 12,22 |
| 12 V battery current | `12VBatt_Curr_Hioki_analog10hz__I5__A` | Numeric | A | 12 V battery current. | 10,857 |
| DC–DC current | `DCDC_Out_Curr_Hioki_analog10hz__I6__A` | Numeric | A | Output current of DC–DC converter. | 0,028 |
| DC–DC power | `DCDC_Out_Power_Hioki_analog10hz__P6__W` | Numeric | W | Output power of DC–DC converter. | -0,11 |
| Heater current | `Heater_Curr_Hioki_analog10hz__I7__A` | Numeric | A | Current drawn by heater circuit. | -0,005 |
| Heater power | `Heater_Power_Hioki_analog10hz__P7__W` | Numeric | W | Power consumption of heater circuit. | -5,677 |
| HV battery charge (Ah) | `HVBatt_Hioki_IH1__Ah` | Numeric | Ah | Amp-hours discharged from HV battery. | -0,235 |
| HV battery energy (Wh) | `HVBatt_Hioki_WP1__Wh` | Numeric | Wh | Watt-hours drawn from HV battery. | -87 |
| FC cumulative current | `FC_Out_Hioki_IH2__Ah` | Numeric | Ah | Total amp-hours delivered by fuel cell. | 15,857 |
| FC cumulative energy | `FC_Out_Hioki_WP2__Wh` | Numeric | Wh | Total watt-hours produced by fuel cell. | 5439 |
| H₂-water pump voltage | `Pumps_H2_Water_Hioki_U4__V` | Numeric | V | Voltage applied to the hydrogen/water pump | 0,07 |
| H₂-water pump charge (Ah) | `Pumps_H2_Water_Hioki_IH4__Ah` | Numeric | Ah | Cumulative ampere-hours consumed by the hydrogen/water pump system over time. | 0,209 |
| H₂-water pump energy (Wh) | `Pumps_H2_Water_Hioki_WP4__Wh` | Numeric | Wh | Total electrical energy (watt-hours) consumed by the hydrogen/water pump circuit. | 50,5 |
| 12 V battery charge (Ah) | `12VBatt_Hioki_IH5__Ah` | Numeric | Ah | Cumulative ampere-hours drawn from the 12 V battery | -1,189 |
| 12 V battery energy (Wh) | `12VBatt_Hioki_WP5__Wh` | Numeric | Wh | Total energy delivered by the 12 V battery. | -16,941 |
| DC–DC output voltage | `DCDC_Out_Volt_Hioki_P6__V` | Numeric | V | Output voltage of the DC–DC converter | 12,218 |
| DC–DC cumulative charge | `DCDC_Out_Hioki_IH6__Ah` | Numeric | Ah | Total ampere-hours transferred by the DC–DC converter. | 9,035 |
| DC–DC cumulative energy | `DCDC_Out_Hioki_WP6__Wh` | Numeric | Wh | Total electrical energy transferred by the DC–DC converter | 122,412 |
| Heater voltage | `Heater_Curr_Hioki_U7__V` | Numeric | V | Voltage applied to the heater circuit. | 0,078 |
| Heater charge | `Heater_Curr_Hioki_IH7__Ah` | Numeric | Ah | Cumulative ampere-hours consumed by the heater system. | -0,017 |
| Heater energy | `Heater_Curr_Hioki_WP7__Wh` | Numeric | Wh | Total electrical energy consumed by the heater circuit | -4,5 |
| FC reactor temperature | `FC_reactor_temperature_FCDC__C` | Numeric | °C | Temperature of the fuel cell reactor | 0 |
| Cabin temperature | `HVAC_room_temperature_sensor_HVAC__C` | Numeric | °C | Temperature inside the cabin | 0 |
| Regenerative brake torque | `Veh_regenerative_brake_torque_EV__Nm` | Numeric | Nm | Torque recovered by the motor during braking | 0 |
| FC reactor temperature estimate | `FC_reactor_temperature_estimate_degree_FCDC__C` | Numeric | °C | Estimated reactor temperature within the FCDC unit. | 0 |
| FC target output power | `FC_target_output_power_FCDC__kW` | Numeric | kW | Target power output from the fuel cell | 0 |
| FC target current | `FC_target_current_FCDC__A` | Numeric | A | Desired current output from the fuel cell | 0 |
| FC converter estimated water temperature | `FC_converter_estimated_water_temperature_FCDC__C` | Numeric | °C | Estimated water temperature within the fuel cell | 0 |
| FC target voltage | `FC_target_voltage_FCDC__V` | Numeric | V | Target output voltage of the fuel cell | 0 |
| FC converter output voltage | `FC_converter_output_voltage_FCDC__V` | Numeric | V | DC output voltage from the fuel cell DC converter. | 0 |
| FC output power | `FC_output_power_FCDC__kW` | Numeric | kW | Fuel cell power output as measured after the converter stage. | 0 |
| Ambient temperature | `HVAC_ambient_temp_sensor_HVAC__C` | Numeric | °C | Outside air temperature | 0 |
| FC internal resistance | `FC_stack_internal_resistance_FC__ohm` | Numeric | Ω | Internal electrical resistance of the fuel cell | 0,091 |
| H₂ injector 1 request | `FC_hydrogen_injector1_injection_request_FC` | Numeric | - | Hydrogen injection request for injector 1 | 0 |
| H₂ injector 2 request | `FC_hydrogen_injector2_injection_request_FC` | Numeric | - | Hydrogen injection request for injector 2 | 0 |
| H₂ injector 3 request | `FC_hydrogen_injector3_injection_request_FC` | Numeric | - | Hydrogen injection request for injector 3 | 0 |
| FC exhaust valve request | `FC_exhaust_drainage_valve_driving_request_FC` | Numeric | - | Request signal FC exhaust valve | 0 |
| FC converter input voltage | `FC_converter_input_voltage_EV__V` | Numeric | V | Input voltage supplied to the fuel cell converter | 312,6 |
| FC converter output voltage | `FC_converter_output_voltage_EV__V` | Numeric | V | Output voltage from the fuel cell converter | 346,1 |
| Low-range H₂ pressure | `FC_low_range_hydrogen_pressure_FC__kPa` | Numeric | kPa | Hydrogen pressure measured at the low region of the FC system. | 2,41 |
| Medium-range H₂ pressure | `FC_medium_range_hydrogen_pressure_FC__MPa` | Numeric | MPa | Hydrogen pressure measured at the medium region of the FC system. | 1,629 |
| High-range H₂ pressure | `FC_high_range_hydrogen_pressure_FC__MPa` | Numeric | MPa | Hydrogen pressure measured at the high region of the FC system. | 1,31 |
| FC air compressor torque | `FC_air_compressor_motor_torque_EV__Nm` | Numeric | Nm | Torque applied by the air compressor motor | 0 |
| Target low-range H₂ pressure | `FC_target_low_range_hydrogen_pressure_FC__kPa` | Numeric | kPa | Commanded hydrogen pressure target in the low-pressure region. | 2,36 |
| H₂ pump motor temperature | `FC_smoothed_value_of_hydrogen_pump_motor_temp_FC__C` | Numeric | °C | Filtered temperature of the hydrogen pump motor. | 46,346 |
| Medium-range H₂ pressure (smoothed) | `FC_smoothed_value_of_medium_range_hydrogen_pressure_FC__kPa` | Numeric | kPa | Smoothed signal of the medium-range hydrogen pressure | 1537 |
| Drive motor temperature | `EV_drive_motor_temp_EV__C` | Numeric | °C | Temperature of the drive motor. | 58 |
| Drive motor speed | `EV_drive_motor_revolution_EV__rpm` | Numeric | rpm | Rotational speed of the vehicle’s drive motor | 0 |
| Drive motor torque | `EV_drive_motor_execution_torque_EV__Nm` | Numeric | Nm | Torque generated by the drive motor. | -0,875 |
| Radiator valve position | `EV_target_radiator_rotary_valve_position_FC__per` | Numeric | % | Target position of the radiator’s rotary valve | 0 |
| Barometric pressure (smoothed) | `FC_smoothed_value_of_barometric_pressure_FC__kPa` | Numeric | kPa | Filtered atmospheric pressure value | -4,17 |
| Low-voltage before boost | `EV_vl_voltage_before_boosting_EV__V` | Numeric | V | Voltage level on the low-voltage side before boosting | 0 |
| High-voltage after boost | `EV_vh_voltage_after_boosting_EV__V` | Numeric | V | Voltage level on the high-voltage side after boosting | 0 |
| Boost ratio | `EV_boost_ratio_EV__per` | Numeric | % | Ratio of output to input voltage of the boost converter. | 18 |
| HV battery inlet air temperature | `HVBatt_inhaling_air_temp_EV__C` | Numeric | °C | Temperature of air entering the high-voltage battery | 24,006 |
| HV battery temperature (tb1) | `HVBatt_temp_of_battery_tb1_EV__C` | Numeric | °C | Temperature of high-voltage battery tb1. | 24,736 |
| HV battery temperature (tb2) | `HVBatt_temp_of_battery_tb2_EV__C` | Numeric | °C | Temperature of high-voltage battery tb2 | 24,947 |
| HV battery temperature (tb3) | `HVBatt_temp_of_battery_tb3_EV__C` | Numeric | °C | Temperature of high-voltage battery tb3 | 24,947 |
| HV battery power limit (with control) | `HVBatt_win_control_limit_power_EV__kW` | Numeric | kW | Battery power with control system | -30 |
| HV battery power limit (without control) | `HVBatt_wout_control_limit_power_EV__kW` | Numeric | kW | Battery power without control system | 25 |
| HVAC evaporator fin temperature | `HVAC_evaporator_fin_thermistor_HVAC__C` | Numeric | °C | Temperature of the evaporator fins | 23,5 |
| HVAC pressure | `HVAC_regulator_pressure_sensor_HVAC__kPa` | Numeric | kPa | Pressure in the HVAC circuit | 1442,25 |
| Driver set temperature | `HVAC_set_temp_driver_side_HVAC__F` | Numeric | °F | Cabin temperature for the driver side. | 41 |
| Passenger set temperature | `HVAC_set_temp_passenger_side_HVAC__F` | Numeric | °F | Cabin temperature for the passenger side. | 41 |
| Glass temperature | `HVAC_glass_temp_HVAC__C` | Numeric | °C | Temperature of the cabin glass surface. | 21,62 |
| HV battery block voltage 1 | `HVBatt_battery_block_voltage_v01_EV__V` | Numeric | V | Voltage of the first high-voltage battery block. | 16,408 |
| HV battery block voltage 2 | `HVBatt_battery_block_voltage_v02_EV__V` | Numeric | V | Voltage of the second high-voltage battery block. | 16,387 |
| HV battery block voltage 3 | `HVBatt_battery_block_voltage_v03_EV__V` | Numeric | V | Voltage of the third high-voltage battery block. | 16,387 |
| HV battery block voltage 4 | `HVBatt_battery_block_voltage_v04_EV__V` | Numeric | V | Voltage of the fourth high-voltage battery block. | 16,337 |
| HV battery block voltage 5 | `HVBatt_battery_block_voltage_v05_EV__V` | Numeric | V | Voltage of the fifth high-voltage battery block. | 16,368 |
| HV battery block voltage 6 | `HVBatt_battery_block_voltage_v06_EV__V` | Numeric | V | Voltage of the sixth high-voltage battery block. | 16,387 |
| HV battery block voltage 7 | `HVBatt_battery_block_voltage_v07_EV__V` | Numeric | V | Voltage of the seventh high-voltage battery block. | 16,337 |
| HV battery block voltage 8 | `HVBatt_battery_block_voltage_v08_EV__V` | Numeric | V | Voltage of the eighth high-voltage battery block. | 16,368 |
| HV battery block voltage 9 | `HVBatt_battery_block_voltage_v09_EV__V` | Numeric | V | Voltage of the ninth high-voltage battery block. | 16,368 |
| HV battery block voltage 10 | `HVBatt_battery_block_voltage_v10_EV__V` | Numeric | V | Voltage of the tenth high-voltage battery block. | 16,387 |
| HV battery block voltage 11 | `HVBatt_battery_block_voltage_v11_EV__V` | Numeric | V | Voltage of the eleventh high-voltage battery block. | 16,337 |
| HV battery block voltage 12 | `HVBatt_battery_block_voltage_v12_EV__V` | Numeric | V | Voltage of the twelfth high-voltage battery block. | 16,387 |
| HV battery block voltage 13 | `HVBatt_battery_block_voltage_v13_EV__V` | Numeric | V | Voltage of the thirteenth high-voltage battery block. | 16,368 |
| HV battery block voltage 14 | `HVBatt_battery_block_voltage_v14_EV__V` | Numeric | V | Voltage of the fourteenth high-voltage battery block. | 16,387 |
| HV battery block voltage 15 | `HVBatt_battery_block_voltage_v15_EV__V` | Numeric | V | Voltage of the fifteenth high-voltage battery block. | 16,337 |
| HV battery block voltage 16 | `HVBatt_battery_block_voltage_v16_EV__V` | Numeric | V | Voltage of the sixteenth high-voltage battery block. | 16,387 |
| HV battery block voltage 17 | `HVBatt_battery_block_voltage_v17_EV__V` | Numeric | V | Voltage of the seventeenth high-voltage battery block. | 16,387 |
| Glass surroundings temperature | `HVAC_glass_surroundings_temp_HVAC__C` | Numeric | °C | Temperature of the air around the vehicle glass surfaces. | 22,54 |
| Glass humidity | `HVAC_glass_humidity_HVAC__per` | Numeric | % | Relative humidity near the glass surfaces. | 60,879 |

---

# 4. Analytics, Scope & Update Frequency

### Temporal Scope

* Based on driving cycles or historical segments
* Reinforcement learning evaluated offline
* Fully reproducible

### Update Frequency

* On-demand

### Outputs

* Energy-management decisions
* Fuel-cell usage profiles
* Battery usage profiles
* Hydrogen consumption metrics
* Efficiency indicators
* SoC evolution

---

# 5. Evaluation Protocols & Metrics

## Purpose

Ensure:

* Reliability
* Accuracy
* Interpretability
* Practical usability

---

## 5.1 Data Usage & Analytical Protocol

* Uses defined driving cycles
* Fully reproducible
* Based on fixed datasets and configurations

---

## 5.2 Data Gaps & Exceptions

* Missing data handled explicitly
* Insufficient data → structured error or fallback
* All cases documented

---

## 5.3 KPIs

* **Hydrogen consumption reduction**
* **Driving range improvement**

Both measured against a baseline strategy.

---

# 6. Deliverables & Submissions

## 6.1 Deliverable Reports

### 1. Pre-Service Report

* Methodology
* Clustering approach
* Architecture
* Integration

### 2. Intermediate Report

* Progress
* Results
* KPI tracking
* Adjustments

### 3. Final Report

* Final results
* Insights
* Improvements
* Scaling strategy

---

## 6.2 Technical Specifications

* API documentation
* Data formats
* Authentication
* Deployment (Docker or alternative)
* Versioning & configuration
* Security & compliance

---

# Airline Boarding Simulation

## Overview

This project develops a Python-based simulation to evaluate and compare different airline boarding strategies. The objective is to identify which boarding policy minimizes the total time required to board an aircraft while accounting for passenger behavior, carry-on luggage, aisle congestion, and seat interference.

The simulation models a 100-seat aircraft with 25 rows and four seats per row. Passengers are assigned seats and may or may not carry hand luggage.

## Boarding Policies

Four boarding strategies are implemented and compared:

- **Back-to-Front:** Passengers board in groups, starting from the rear rows and moving toward the front.
- **Random:** Passengers board in a completely random order.
- **WILMA (Window-Middle-Aisle):** Window-seat passengers board first, followed by aisle-seat passengers.
- **Steffen Method:** An adaptation of the Steffen boarding method, prioritizing window seats and alternating rows to reduce aisle congestion and passenger interference.

## Simulation Model

The simulation engine models passenger movement and boarding operations, including:

- Passenger movement through the aircraft aisle.
- Different walking speeds depending on whether passengers carry hand luggage.
- Carry-on storage and seating times.
- Aisle occupancy and spacing constraints.
- Passengers temporarily standing up to allow others to reach window seats.

The simulation uses a discrete-time approach and tracks passenger states throughout the boarding process.

## Statistical Analysis

Monte Carlo simulations are used to estimate boarding performance under different scenarios.

The analysis includes:

- Expected boarding time.
- Standard deviation of boarding time.
- Monte Carlo estimation error.
- Comparison between scenarios where no passengers, all passengers, or 50% of passengers carry hand luggage.
- Evaluation of the number of simulations required for reliable estimates.

The main experiments use 1,000 simulations per scenario.

## Business Analysis and Extensions

The project also explores the economic implications of boarding efficiency, including the trade-off between operational delay costs and leaving seats empty.

Additional experiments investigate alternative boarding priorities:

- **Priority boarding:** Passengers can pay an additional fee to board first.
- **Carry-on priority:** Passengers with hand luggage board before those without it.
- **No carry-on priority:** Passengers without hand luggage board first.

These scenarios are evaluated to understand their impact on boarding time and potential airline revenue.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Academic Context

Group project developed for *Aplicaciones Computacionales en Negocios* at Universidad Torcuato Di Tella (August 2026).

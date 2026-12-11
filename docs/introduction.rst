==================
Introduction
==================
**CHPconnect** is a deterministic mixed-integer linear programming (MILP) optimisation model designed to determine the
minimum-cost operating schedule of an industrial combined heat and power (CHP) plant. The model considers the plant's
internal electricity consumption and steam demand, as well as its participation in Spanish electricity markets and services.

A key feature of **CHPconnect** is its sequential optimisation procedure, which represents the successive stages of
electricity market participation, from day-ahead scheduling (D-1) to the activation of balancing services.
The procedure consists of four optimisation sequences, in which decisions obtained in one sequence are transferred as
input data to the subsequent sequence.


Characteristics
~~~~~~~~~~~~~~~

The main characteristics of **CHPconnect** are:

* **Deterministic MILP formulation:** the model determines the plant's operating decisions by minimising total operating costs, subject to technical and operational constraints.
* **Sequential market representation:** electricity market participation is represented through four consecutive optimisation sequences, reflecting the progression from day-ahead scheduling to the activation of balancing services.
* **Integrated electricity and steam management:** the model jointly optimises electricity generation, steam production and internal energy consumption, accounting for the operational characteristics of the CHP units.
* **Operational constraints:** generation limits, multiple start-up sequences, variable combined efficiency, minimum up and down times, ramping limits and the relationships between electrical and thermal production are explicitly represented.
* **Grid connection capacity design:** contracted power is design according to the electric power market time-of-use periods.
* **Economic assessment:** fuel consumption, emissions, steam condensation, start-up and shut-down costs, and revenues from electricity market participation are considered in the optimisation.

Model Scope
~~~~~~~~~~~

**CHPconnect** represents the operation of an industrial CHP plant, including its electricity and steam production units
and the main processes required to meet the installation's internal energy demands. The user can define different steam
pressure levels to represent the requirements of the industrial process.

The model can represent additional steam production through supplementary fuel combustion (co-firing) and
independent boilers using an alternative fuel. It also considers electricity imports from and exports to the grid,
as well as the optimisation of contracted electrical capacity for each tariff period.

The electricity markets and services represented in **CHPconnect** are:

* **Day-ahead market (DA):** electricity purchases and sales.
* **Intraday market (ID):** electricity purchases and sales through intraday auctions.
* **Automatic Frequency Restoration Reserve (aFRR):** upward and downward reserve capacity and the corresponding activated energy.
* **Technical constraints (TC):** Phase 1 of the technical constraints resolution process, based on security criteria.
* **Active Demand Response Service (SRAD):** reserve capacity and the corresponding activated energy.

**CHPconnect** uses a four-sequence optimisation procedure to represent the participation of the CHP plant in the
electricity markets:

1. **Sequence 1 – Day-ahead market, technical constraints and SRAD:** determines electricity purchases and sales in the day-ahead market, represents Phase 1 of technical constraints and determines the reserve capacity assigned to the SRAD.
2. **Sequence 2 – aFRR reserve capacity:** adjusts the CHP units' operating schedules, considering the decisions from Sequence 1, to determine the upward and downward reserve capacity offered in the aFRR market.
3. **Sequence 3 – Intraday market:** determines electricity purchases and sales in the intraday market, taking into account the operational and reserve capacity commitments established in the previous sequences.
4. **Sequence 4 – Reserve activation:** determines the activation of the reserve capacity previously assigned to the aFRR and SRAD services, using the corresponding activation coefficients to calculate the activated energy and adjust the generation schedule.

The model also allows individual electricity markets and services to be disabled, with the exception of
the day-ahead market. This functionality facilitates the definition of alternative operating scenarios and the
assessment of the impact of participation in specific markets on the plant's operating costs and schedule.

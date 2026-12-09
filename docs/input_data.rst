==========
Input data
==========

All the input files must be in a folder with the name of the case study.

The `Yes`/`No` option flags below also accept an integer `1` (or `1.0`) in place of `Yes` and `0` in place of `No`.

Acronyms
--------

==========  ====================================================================
Acronym     Description
==========  ====================================================================
BM          Balancing market (aFRR)
CHP         Combined heat and power unit
DA          Day-ahead (market)
ID          Intraday (market)
SRAD        Servicio de respuesta activa de la demanda
SU/SD       Start-up/shutdown
TC          Technical constraints
Up/Dw       Upwards/downwards direction
==========  ====================================================================

Dictionaries. Sets
------------------
The dictionaries include all the possible elements of the corresponding sets included in the optimization problem.

==========================================  ========================================================================================================================
File                                        Description
==========================================  ========================================================================================================================
``CHPconnect_Dict_Generation.csv``          Generation units (e.g., CHP, boiler)
``CHPconnect_Dict_LoadLevel.csv``           Load level (e.g., 01-01 00:00:00+01:00 to 12-31 23:00:00+01:00)
``CHPconnect_Dict_LoadRange.csv``           Operating load range (e.g. 0.1 to 1.0). **It must be a positive decimal <= 1.0**
``CHPconnect_Dict_MarketPeriod.csv``        Power market time-of-use period (e.g., P1 to P6)
``CHPconnect_Dict_Period.csv``              Period or year (e.g., 2025). **It must be a positive integer**
``CHPconnect_Dict_StartUp.csv``             Start-up types for each unit (e.g. hot, cold, warm)
``CHPconnect_Dict_SteamPressureLevel.csv``  Steam pressure levels (e.g., HP, MP, LP)
==========================================  ========================================================================================================================

Input files
-----------
List of the input data files with a brief description.

======================================================  ==========================================================================================================
File                                                    Description
======================================================  ==========================================================================================================
``CHPconnect_Data_BMActivation.csv``                    BM activation coefficients up/dw [p.u.]
``CHPconnect_Data_BMPrice.csv``                         BM reserve [EUR/MW] and energy [EUR/MWh] prices
``CHPconnect_Data_Duration.csv``                        Duration of the load levels [h]
``CHPconnect_Data_EfficiencyCurve.csv``                 Combined efficiency per load range breakpoints for CHP units [p.u.]
``CHPconnect_Data_ElectricDemand.csv``                  Electricity demand per load level [MW]
``CHPconnect_Data_FixedBalancingResDw.csv``             Fixed balancing reserve values in downwards direction per unit [MW]
``CHPconnect_Data_FixedBalancingResUp.csv``             Fixed balancing reserve values in upwards direction per unit [MW]
``CHPconnect_Data_FixedDA.csv``                         Fixed DA values [MW]
``CHPconnect_Data_FixedID.csv``                         Fixed ID values [MW]
``CHPconnect_Data_FixedSRAD.csv``                       Fixed SRAD reserve values [MW]
``CHPconnect_Data_FuelCost.csv``                        Fuels cost per load level [EUR/MWh]
``CHPconnect_Data_Generation.csv``                      Generating units main technical data
``CHPconnect_Data_GridTariffs.csv``                     Power [EUR/MW] and energy [EUR/MWh] terms of grid tariffs and charges per time-of-use period
``CHPconnect_Data_MarketPeriods.csv``                   Power market time-of-use periods mapped to load levels [-]
``CHPconnect_Data_MarketPrice.csv``                     DA and ID prices per load level [EUR/MWh]
``CHPconnect_Data_Option.csv``                          **CHPconnect** model options and switches
``CHPconnect_Data_Parameter.csv``                       **CHPconnect** model main parameters
``CHPconnect_Data_Period.csv``                          Periods (or years) modelled
``CHPconnect_Data_SRAD.csv``                            SRAD reserves [EUR/MW] and energy [EUR/MWh] prices and activation coefficients per load level [-]
``CHPconnect_Data_StartUp.csv``                         Start-up characteristics per unit
``CHPconnect_Data_SteamDemand.csv``                     Steam demand per load level and pressure level [t/h]
``CHPconnect_Data_SteamGeneration.csv``                 Steam generation characteristics per unit and pressure level
``CHPconnect_Data_SUTrajectories.csv``                  Start-up electric power trajectories per unit [MW]
``CHPconnect_Data_TechnicalConstraints.csv``            TC orders and prices un upwards and downwards directions per load level
======================================================  ==========================================================================================================

Options
~~~~~~~~
A description of the options included in the file ``CHPconnect_Data_Option.csv`` follows:

===================  ===============================================================   ====================================================
File                 Description
===================  ===============================================================   ====================================================
IDMarket             Indicator of intraday market participation                        {0 ignore participation, 1 activated}
BMarket              Indicator of balancing market participation                       {0 ignore participation, 1 activated}
TCMarket             Indicator of technical constraints activation                     {0 ignore participation, 1 activated}
SRAD                 Indicator of SRAD participation                                   {0 ignore participation, 1 activated}
Seq1                 Indicator of Sequence 1 (DA + TC + SRAD reserves)                 {0 deactivated, 1 activated}
Seq2                 Indicator of Sequence 2 (BM reserves)                             {0 deactivated, 1 activated}
Seq3                 Indicator of Sequence 3 (ID)                                      {0 deactivated, 1 activated}
Seq4                 Indicator of Sequence 4 (BM and SRAD energy activation)           {0 deactivated, 1 activated}
===================  ===============================================================   ====================================================

Only one sequence at a time can be activated.

Parameters
~~~~~~~~~~
A description of the system parameters included in the file ``CHPconnect_Data_Parameter.csv`` follows:

====================  ======================================================================================================         ===========
File                  Description
====================  ======================================================================================================         ===========
PNSCost               Cost of power not served                                                                                       EUR/MW
CoolingCost           Cost of excess steam condensation                                                                              EUR/ton
CO2Cost               Cost of CO2 emissions                                                                                          EUR/tCO2
GCPCapacity           Maximum grid connection point capacity                                                                         MW
VAT                   Value added tax                                                                                                p.u.
SET                   Special electricity tax                                                                                        p.u.
TimeStep              Duration of the time step for the load levels (hourly, bi-hourly, etc.)                                        h
MinRatioDwUp          Minimum ratio downward to upward BM reserves                                                                   p.u.
MaxRatioDwUp          Maximum ratio downward to upward BM reserves                                                                   p.u.
====================  ======================================================================================================         ===========

A time step greater than one hour is a convenient way to reduce the load levels of the time scope.

Duration
~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_Duration.csv`` follows:

==========  ========  ==========================  ==
Identifier  Header    Description
==========  ========  ==========================  ==
Load level  Duration  Duration of the load level  h
==========  ========  ==========================  ==

Load levels with duration 0 are ignored. It is a simple way to use isolated snapshots or representative days or just the first three months instead of all the hours of a year to simplify the optimization problem.

Period
~~~~~~

A description of the data included in the file ``CHPconnect_Data_Period.csv`` follows:

==============  =============  ==============================  =====
Identifier      Header         Description
==============  =============  ==============================  =====
Period          Weight         Weight of each period           p.u.
==============  =============  ==============================  =====

This weight allows the definition of equivalent (representative) years (e.g., year 2030 with a weight of 5 would represent years 2030-2034). Periods are not mathematically connected between them, i.e., no constraints link the operation
at different periods.

Electricity demand
~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_ElectricDemand.csv`` follows:

==========  ==========  =======  ============================================  ==
Identifier  Identifier  Header   Description
==========  ==========  =======  ============================================  ==
Period      Load level  PDemand  Power demand for each load level              MW
==========  ==========  =======  ============================================  ==

Steam demand
~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_SteamDemand.csv`` follows:

==========  ==========  ====================  ===================================================  =====
Identifier  Identifier  Header                Description
==========  ==========  ====================  ===================================================  =====
Period      Load level  Steam pressure level  Steam demand per pressure level for each load level  ton/h
==========  ==========  ====================  ===================================================  =====

Electricity generation
~~~~~~~~~~~~~~~~~~~~~~
A description of the data included for each generating unit in the file ``CHPconnect_Data_Generation.csv`` follows:

===============  ====================  ================================================================================================  ===================================
Identifier       Header                Description
===============  ====================  ================================================================================================  ===================================
Generation unit  IndCogeneration       Indicator of CHP unit                                                                             Yes/No
Generation unit  IndFuel               Indicator of fuel ('NaturalGas', 'Alternative')                                                   NaturalGas/Alternative
Generation unit  IndBalancing          Indicator of unit participating in the BM                                                         Yes/No
Generation unit  MaximumPower          Maximum power output                                                                              MW
Generation unit  MinimumPower          Minimum power output                                                                              MW
Generation unit  Efficiency            Fixed total efficiency (if no efficiency curve applies)                                           p.u.
Generation unit  EfficiencyCofired     Fixed efficiency in the cofiring mode                                                             p.u.
Generation unit  RampUp                Ramp up rate for generating units                                                                 MW/h
Generation unit  RampDown              Ramp down rate for generating units                                                               MW/h
Generation unit  UpTime                Minimum uptime                                                                                    h
Generation unit  DownTime              Minimum downtime                                                                                  h
Generation unit  SDDuration            Duration of the shutdown ramping process                                                          h
Generation unit  ShutDownCost          Fixed shutdown cost                                                                               EUR
Generation unit  UnitaryStartUpCost    Fixed start-up cost (only if multiple start-ups do not apply)                                     EUR
Generation unit  CO2EmissionRate       CO2 emission rate. It can be negative for units capturing CO2                                     tCO2/MWh
===============  ====================  ================================================================================================  ===================================

Steam generation
~~~~~~~~~~~~~~~~
A description of the data included for each generating unit in the file ``CHPconnect_Data_SteamGeneration.csv`` follows:

===============  ==============  ====================  ================================================================================================  ===================================
Identifier       Identifier      Header                Description
===============  ==============  ====================  ================================================================================================  ===================================
Generation unit  Pressure level  IndCofired            Indicator of cofiring mode per unit and pressure level                                            Yes/No
Generation unit  Pressure level  MaxFlow               Maximum steam flow output per unit and pressure level (no cofiring)                               ton/h
Generation unit  Pressure level  MinFlow               Minimum steam flow output per unit and pressure level                                             ton/h
Generation unit  Pressure level  InletH                Inlet water enthalpy per unit and pressure level                                                  MWh/ton
Generation unit  Pressure level  OutletH               Outlet water enthalpy per unit and pressure level                                                 MWh/ton
Generation unit  Pressure level  MaxFlowCofired        Maximum steam flow output in cofiring mode                                                        ton/h
===============  ==============  ====================  ================================================================================================  ===================================

Efficiency curve
~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_EfficiencyCurve.csv`` follows:

==============  ===============  ==========  ====================================  ====
Identifier      Identifier       Header      Description
==============  ===============  ==========  ====================================  ====
Load range      Generation unit  Efficiency  Efficiency per load range breakpoint  p.u.
==============  ===============  ==========  ====================================  ====

Fuel costs
~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_FuelCost.csv`` follows:

==============  ==========  ===========  =============================  ========
Identifier      Identifier  Header       Description
==============  ==========  ===========  =============================  ========
Period          Load level  NaturalGas   Cost by load level             EUR/MWh
Period          Load level  Alternative  Cost by load level             EUR/MWh
==============  ==========  ===========  =============================  ========

Start-up sequences
~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_StartUp.csv`` follows:

===============  ===========  ===========  =============================================================  ===
Identifier       Identifier   Header       Description
===============  ===========  ===========  =============================================================  ===
Generation unit  SU type      StartUpCost  Cost of start-up sequence per unit                             EUR
Generation unit  SU type      PowerSyn     Power at which the unit is synchronized per sequence           MW
Generation unit  SU type      SUDuration   Duration of the start-up sequence                              h
Generation unit  SU type      OffDuration  Minimum nr of hours before the sequence can be activated       h
===============  ===========  ===========  =============================================================  ===

Start-up trajectories
~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_SUTrajectories.csv`` follows:

===============  ===========  =============  ===========  =============================================================  ===
Identifier       Identifier   Identifier     Header       Description
===============  ===========  =============  ===========  =============================================================  ===
Generation unit  SU type      Timestep (i)   Psu_i        Power at each start-up sequence hourly timestep i              MW
===============  ===========  =============  ===========  =============================================================  ===

For each unit, all start-up sequences must be defined using the same number of hourly timestep (i).
The number of timesteps (i) must equal the duration of the coldest start-up sequence plus 1 (one).

Shutdown trajectories
~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_SDTrajectory.csv`` follows:

===============  =============  ===========  =============================================================  ===
Identifier       Identifier     Header       Description
===============  =============  ===========  =============================================================  ===
Generation unit  Timestep (i)   Psd_i        Power at each shutdown hourly timestep i                       MW
===============  =============  ===========  =============================================================  ===

For each unit, the number of timesteps (i) must equal the duration of the shutdown plus 1 (one).

Market time-of-use periods
~~~~~~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_MarketPeriod.csv`` follows:

==============  ==========  ==============  ===================================================  =======
Identifier      Identifier  Header          Description
==============  ==========  ==============  ===================================================  =======
Period          Load level  Market period   Market time-of-use period mapped to the load-level   {1,0}
==============  ==========  ==============  ===================================================  =======

Grid tariffs and charges
~~~~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_GridTariffs.csv`` follows:

==============  =============  ===========  =================================================  =======
Identifier      Identifier     Header       Description
==============  =============  ===========  =================================================  =======
Period          Market period  Power term   Sum of charge and tariff per market period         EUR/MW
Period          Market period  Energy term  Sum of charge and tariff per market period         EUR/MWh
==============  =============  ===========  =================================================  =======

Market prices
~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_MarketPrice.csv`` follows:

==============  ==========  ======  ==========================================  =======
Identifier      Identifier  Header  Description
==============  ==========  ======  ==========================================  =======
Period          Load level  DA      DA hourly market prices                     EUR/MWh
Period          Load level  ID      ID hourly market prices                     EUR/MWh
==============  ==========  ======  ==========================================  =======

BM activation coefficients
~~~~~~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_BMActivation.csv`` follows:

==============  ==========  ============  =============================================  ====
Identifier      Identifier  Header        Description
==============  ==========  ============  =============================================  ====
Period          Load level  ActivationUp  Activation coefficient in upwards direction    p.u.
Period          Load level  ActivationDw  Activation coefficient in downwards direction  p.u.
==============  ==========  ============  =============================================  ====

Automatic Frequency Restoration Reserves (aFRR) activation coefficients are extracted from REE data as the
ratio between total reserve requirement and activated energy on each hour.

Balancing market prices
~~~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_BMPrice.csv`` follows:

==============  ==========  =========  ===================================================  =======
Identifier      Identifier  Header     Description
==============  ==========  =========  ===================================================  =======
Period          Load level  ReserveUp  aFRR reserve price in the upwards direction          EUR/MW
Period          Load level  ReserveDw  aFRR reserve price in the downwards direction        EUR/MW
Period          Load level  EnergyUp   aFRR energy price in the upwards direction           EUR/MW
Period          Load level  EnergyDw   aFRR energy price in the downwards direction         EUR/MW
==============  ==========  =========  ===================================================  =======

Technical Constraints
~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_TechnicalConstraints.csv`` follows:

==============  ==========  =========  =============================================================  ======
Identifier      Identifier  Header     Description
==============  ==========  =========  =============================================================  ======
Period          Load level  TCUp       Upwards technical constraint order by load level               MW
Period          Load level  TCDw       Downwards technical constraint order by load level             MW
Period          Load level  PriceUp    Upwards technical constraint price by load level               EUR/MW
Period          Load level  PriceDw    Upwards technical constraint price by load level               EUR/MW
==============  ==========  =========  =============================================================  ======

SRAD
~~~~

A description of the data included in the file ``CHPconnect_Data_SRAD.csv`` follows:

==============  ==========  ==========  =============================================================  =======
Identifier      Identifier  Header      Description
==============  ==========  ==========  =============================================================  =======
Period          Load level  ResPrice    SRAD reserve price by load level                               EUR/MW
Period          Load level  ActPrice    SRAD energy price by load level                                EUR/MWh
Period          Load level  Activation  SRAD energy activation by load level                           p.u.
==============  ==========  ==========  =============================================================  =======

Fixed DA values
~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_FixedDA.csv`` follows:

==============  ==========  ==========  =============================================================  =======
Identifier      Identifier  Header      Description
==============  ==========  ==========  =============================================================  =======
Period          Load level  DAPurchase  Fixed DA purchase value by load level                          MW
Period          Load level  DASale      Fixed DA sale value by load level                              MW
==============  ==========  ==========  =============================================================  =======

Fixed ID values
~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_FixedID.csv`` follows:

==============  ==========  ==========  =============================================================  =======
Identifier      Identifier  Header      Description
==============  ==========  ==========  =============================================================  =======
Period          Load level  IDPurchase  Fixed ID purchase value by load level                          MW
Period          Load level  IDSale      Fixed ID sale value by load level                              MW
==============  ==========  ==========  =============================================================  =======

Fixed SRAD values
~~~~~~~~~~~~~~~~~

A description of the data included in the file ``CHPconnect_Data_FixedSRAD.csv`` follows:

==============  ==========  ===============  =============================================================  =======
Identifier      Identifier  Header           Description
==============  ==========  ===============  =============================================================  =======
Period          Load level  Generation unit  Fixed SRAD reserve value by unit and load level                MW
==============  ==========  ===============  =============================================================  =======

Fixed BM reserves values
~~~~~~~~~~~~~~~~~~~~~~~~

A description of the data included in the files ``CHPconnect_Data_FixedBalancingResUp.csv`` and ``CHPconnect_Data_FixedBalancingResDw.csv`` follows:

==============  ==========  ===============  =================================================================  =======
Identifier      Identifier  Header           Description
==============  ==========  ===============  =================================================================  =======
Period          Load level  Generation unit  Fixed BM reserve value by unit and load level in up/dw directions  MW
==============  ==========  ===============  =================================================================  =======
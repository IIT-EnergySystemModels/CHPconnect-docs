=================
Model formulation
=================

Here we present the mathematical formulation of the optimization problem solved by the **CHPconnect** model and some references related to it:

* M.B. Elgersma, G. Morales-España, K.I. Aardal, N. Helistö, J. Kiviluoma, and M.M. de Weerdt, ‘Tight MIP Formulations for Optimal Operation and Investment of Storage Including Reserves’, May 06, 2025 `10.48550/arXiv.2411.17484 <https://doi.org/10.48550/arXiv.2411.17484>`_
* J.F. Gutierrez-Guerra, J.P. Chaves-Ávila, A. Ramos, M. Bartlett, and J. Pålsson, "Biomass CHP combined with steam generating heat pumps: a multi-market strategy for industrial decarbonisation", Energy Conversion and Management: X, vol. 31, p. 102018, Sep. 2026 `10.1016/j.ecmx.2026.102018 <https://doi.org/10.1016/j.ecmx.2026.102018>`_

Acronyms
--------

==========  =============================================
Acronym     Description
==========  =============================================
:math:`BM`  Balancing market (aFRR)
:math:`DA`  Day-ahead market
:math:`ID`  Intraday market
:math:`P`   Electric power
:math:`Q`   Thermal (steam) power
:math:`TC`  Technical constraints
==========  =============================================

Indices
-------

==============  ========================================================================
:math:`p`       Period (e.g., year)
:math:`t`       Load level (e.g., hour)
:math:`m`       Power market time-of-use period (e.g., P6)
:math:`s`       Steam pressure level (e.g., HP)
:math:`g`       All generation units
:math:`g_c`     CHP units
:math:`g_x`     Thermal units (boilers)
:math:`l`       Start-up types
:math:`sui`     Start-up timesteps
:math:`sdi`     Shutdown timesteps
:math:`ls`      Linear segments between consecutive load range breakpoints
==============  ========================================================================

Parameters
----------

They are written in **uppercase** letters.

==================  ====================================================  =========
**General**         Description                                           Unit
------------------  ----------------------------------------------------  ---------
:math:`WG_p`        Period (year) weight                                  p.u.
:math:`C^{CO_2}`    Cost of emissions                                     EUR/tCO2
:math:`VAT`         Value added tax                                       p.u.
:math:`SET`         Special electricity tax                               p.u.
:math:`DUR_t`       Duration of each load level                           h
==================  ====================================================  =========

========================  ====================================================  =======
**Electricity Demand**    Description                                           Unit
------------------------  ----------------------------------------------------  -------
:math:`D^P_t`             Electricity demand                                    MW
:math:`C^{PNS}`           Cost of energy not served                             EUR/MW
========================  ====================================================  =======

========================  ==============================  =======
**Steam Demand**          Description                     Unit
------------------------  ------------------------------  -------
:math:`D^Q_{ts}`          Steam demand by pressure level  ton/h
:math:`C^{Cooling}`       Cost of cooling excess steam    EUR/ton
========================  ==============================  =======

=================================================================  ==============================================================  ================
**Generation system**                                              Description                                                     Unit
-----------------------------------------------------------------  --------------------------------------------------------------  ----------------
:math:`\underline{P}_{g_c}, \overline{P}_{g_c}`                    Minimum and maximum electric power output                       MW
:math:`\underline{Q}_g, \overline{Q}_g`                            Minimum and maximum thermal power output                        MW
:math:`\underline{S}_{gs}, \overline{S}_{gs}`                      Minimum and maximum steam flow in unfired mode                  ton/h
:math:`\underline{F}_{g}, \overline{F}_{g}`                        Minimum and maximum fuel input                                  MW
:math:`\delta^{H}_{gs}`                                            Enthalpy difference                                             MWh/ton
:math:`PQ^{slope}_{g_c}`                                           Slope of P-Q line of a cogeneration unit in unfired mode
:math:`E_{g_x}`                                                    Boiler efficiency                                               p.u.
:math:`E^{slope}_{g_cls}`                                          CHP partial efficiency segment slope
:math:`E^{int}_{g_cls}`                                            CHP partial efficiency segment intercept
:math:`\overline{Q}^{cof}_g`                                       Maximum cofired thermal power output                            MW
:math:`\overline{S}^{cof}_g`                                       Maximum cofired steam flow                                      ton/h
:math:`E^{cof}_{g}`                                                Cofiring efficiency                                             p.u.
:math:`RU_g, RD_g`                                                 Ramp up/down                                                    MW/h
:math:`TU_t, TD_t`                                                 Minimum uptime and downtime                                     h
:math:`C^f_{ptg}`                                                  Fuel cost                                                       EUR/MWh
:math:`C^{SD}_g`                                                   Shutdown cost                                                   EUR
:math:`DUR^{SD}_g`                                                 Shutdown duration                                               h
:math:`P^{SD}_{g_csdi}`                                            Power at the beginning of the ith shutdown timestep             MW
:math:`C^{SU}_{g_x}`                                               Boiler start-up cost                                            EUR
:math:`C^{SU}_{g_cl}`                                              CHP start-up cost per type                                      EUR
:math:`DUR^{SU}_{g_cl}`                                            CHP start-up duration per type                                  h
:math:`\overline{DUR}^{SU}_{g_c}`                                  Maximum CHP start-up duration                                   h
:math:`DUR^{Off}_{g_cl}`                                           Minimum nr of hours before the start-up type is activated       h                                  h
:math:`P^{SU}_{g_clsui}`                                           Power at the beginning of the ith start-up timestep             MW
:math:`ER^{CO_2}_g`                                                CO2 emission rate                                               tCO2/MWh
=================================================================  ==============================================================  ================

========================  ====================================================  =======
**Grid connection**       Description                                           Unit
------------------------  ----------------------------------------------------  -------
:math:`Cap^{GCP}`         Maximum grid connection point capacity                MW
:math:`C^{GCP}_{pm}`      Power tariff and charges                              EUR/MW
:math:`MP_{ptm}`          Market time-of-use period
========================  ====================================================  =======

=============================  ========================  =======
**DA market**                  Description               Unit
-----------------------------  ------------------------  -------
:math:`\lambda^{DA}_{pt}       DA sale price             EUR/MWh
:math:`\C^{DA}_{pt}            DA purchase cost          EUR/MWh
============================== ========================  =======

=============================  ========================  =======
**ID market**                  Description               Unit
-----------------------------  ------------------------  -------
:math:`\lambda^{ID}_{pt}       ID sale price             EUR/MWh
:math:`\C^{ID}_{pt}            ID purchase cost          EUR/MWh
============================== ========================  =======

============================================================  ==================================================================  =======
**Balancing market**                                          Description                                                         Unit
------------------------------------------------------------  ------------------------------------------------------------------  -------
:math:`\lambda^{BM_{ResUp}}_{pt}, \lambda^{BM_{ResDw}}_{pt}`  Upward and downward BM reserve price                                EUR/MW
:math:`\lambda^{BM_{EnUp}}_{pt}, \lambda^{BM_{EnDw}}_{pt}`    Upward and downward BM energy price                                 EUR/MWh
:math:`Act^{BM_{Up}}_{pt}, Act^{BM_{Dw}}_{pt}`                Upward and downward BM reserve activation coefficients              p.u.
:math:`\underline{R}^{BM}, \overline{R}^{BM}`                 Minimum and maximum ratios downward to upward BM reserves           p.u.
============================================================  ==================================================================  =======

============================================================  ==================================================================  =======
**SRAD**                                                      Description                                                         Unit
------------------------------------------------------------  ------------------------------------------------------------------  -------
:math:`\lambda^{SRAD_{Res}}_{pt}`                             SRAD reserve price                                                  EUR/MW
:math:`\lambda^{SRAD_{Act}}_{pt}`                             SRAD activation price                                               EUR/MWh
:math:`Act^{SRAD}_{pt}`                                       SRAD reserve activation coefficient                                 p.u.
============================================================  ==================================================================  =======

============================================================  ==================================================================  =======
**Technical constraints**                                     Description                                                         Unit
------------------------------------------------------------  ------------------------------------------------------------------  -------
:math:`\lambda^{TC_{Up}}_{pt}, \lambda^{TC_{Dw}}_{pt}`        Upward and downward technical constraint price                      EUR/MW
:math:`TC^{Up}_{pt}, TC^{Dw}_{pt}`                            Upward and downward technical constraint order                      MW
============================================================  ==================================================================  =======

Variables
---------

They are written in lower letters.

============================================================  ==============================================================================  ================
**Variable**                                                  Description                                                                     Unit
------------------------------------------------------------  ------------------------------------------------------------------------------  ----------------
:math:`chp_{ptg_c}`                                           Combined electric and thermal power output                                      MW
:math:`p_{ptg_c}`                                             Electric power output                                                           MW
:math:`p^{2^{nd}B}_{ptg_c}`                                   Electric power above minimum output                                             MW
:math:`q_{ptg}`                                               Thermal power output                                                            MW
:math:`q^{2^{nd}B}_{ptg}`                                     Thermal power above minimum output                                              MW
:math:`q^{cof}_{ptg_c}`                                       Cofired thermal power output                                                    MW
:math:`s_{ptgs}`                                              Steam flow per pressure level                                                   ton/h
:math:`s^{2^{nd}B}_{ptgs}`                                    Steam flow above minimum output per pressure level                              ton/h
:math:`s^{cof}_{ptgs}`                                        Cofired steam flow per pressure level                                           ton/h
:math:`s^{waste}_{ptgs}`                                      Excess steam flow per pressure level                                            ton/h
:math:`f_{ptg}`                                               Fuel input                                                                      MWh
:math:`f^{2^{nd}B}_{ptg}`                                     Fuel input above minimum value                                                  MWh
:math:`uc_{ptg}`                                              Unit commitment                                                                 {0,1}
:math:`su_{ptg}`                                              Unit start-up                                                                   (0,1)
:math:`sd_{ptg}`                                              Unit shutdown                                                                   (0,1)
:math:`su^{type}_{ptg_cl}`                                    Unit start-up type activation                                                   (0,1)
:math:`cp_{pm}`                                               Plant's contracted power per market period                                      MW
:math:`da^{pur}_{pt}`                                         DA purchase                                                                     MW
:math:`da^{sale}_{pt}`                                        DA sale                                                                         MW
:math:`da^{ind}_{pt}`                                         DA purchase indicator                                                           {0,1}
:math:`id^{pur}_{pt}`                                         ID purchase                                                                     MW
:math:`id^{sale}_{pt}`                                        ID sale                                                                         MW
:math:`bm^{ind}_{ptg_c}`                                      BM upwards energy indicator                                                     {0,1}
:math:`r^{BM,up}_{ptg_c}, r^{BM,dw}_{ptg_c}`                  BM reserve up/down                                                              MW
:math:`e^{BM,up}_{ptg_c}, e^{BM,dw}_{ptg_c}`                  BM energy up/down                                                               MWh
:math:`r^{SRAD}_{ptg_c}`                                      SRAD hourly reserve                                                             MW
:math:`r^{SRAD}_{p}`                                          SRAD annual reserve                                                             MW
:math:`e^{SRAD}_{ptg_c}`                                      SRAD energy activation                                                          MWh
:math:`rev_{pt}`                                              Plant's hourly revenue                                                          EUR
:math:`rev`                                                   Plant's total revenue                                                           EUR
:math:`c^{op}_{pt}`                                           Plant's hourly operational cost                                                 EUR
:math:`c^{op}`                                                Plant's total operational cost                                                  EUR
:math:`c^{pm}`                                                Plant's total power market cost                                                 EUR
:math:`c`                                                     Plant's total cost                                                              EUR
============================================================  ==============================================================================  ================

Equations
---------


**Start-up type** (``eStartUpType``)

.. math::

   su^{type}_{ptg_cl}
   \leq
   \sum_{i=DUR^{Off}_{g_cl}}^{DUR^{Off}_{g_c,l+1}-1}
   sd_{p,t-i,g_c} \quad \forall (p,t,g_c,l):
   (g_c,l)\in l2c,\;
   t\geq DUR^{Off}_{g_c,l+1}


**Unit start-up** (``eUnitStartUp``)

.. math::

   \sum_{(g_c,l)\in l2c}su^{type}_{ptg_cl}
   =su_{ptg_c} \quad\forall (p,t,g_c)


**Minimum up-time** (``eMinUpTime``)

.. math::

   \sum_{i=0}^{TU_{g}-1}su_{p,t-i,g}
   \leq uc_{ptg} \quad\forall (p,t,g): t\geq TU_{g}


**Minimum down-time** (``eMinDwTime``)

.. math::

   \sum_{i=0}^{TD_{g}-1}sd_{p,t-i,g}
   \leq 1-uc_{ptg} \quad\forall (p,t,g): t\geq TD_{g}


**Unit commitment** (``eCommitment``)

.. math::

   uc_{ptg}-uc_{p,t-1,g}
   =su_{ptg}-sd_{ptg} \quad\forall (p,t,g): t>1


**Maximum electric power limit** (``eMaxPPowerLimit``)

.. math::

   \frac{p^{2^{nd}B}_{ptg_c}
   +r^{BM,up}_{ptg_c}
   +r^{SRAD}_{ptg_c}}
   {\overline{P}_{g_c}-\underline{P}_{g_c}}
   \leq
   uc_{ptg_c}-sd_{p,t+1,g_c} \quad\forall (p,t,g_c): t<T


**Minimum electric power limit** (``eMinPPowerLimit``)

.. math::

   \frac{p^{2^{nd}B}_{ptg_c}
   -r^{BM,dw}_{ptg_c}}
   {\overline{P}_{g_c}-\underline{P}_{g_c}}
   \geq 0 \quad\forall (p,t,g_c)


**Maximum thermal power limit** (``eMaxQPowerLimit``)

.. math::

   \frac{q^{2^{nd}B}_{ptg}}
   {\overline{Q}_{g}-\underline{Q}_{g}}
   \leq
   uc_{ptg}-sd_{p,t+1,g} \quad\forall (p,t,g): t<T


**Maximum steam flow limit** (``eMaxFlowLimit``)

.. math::

   \frac{s^{2^{nd}B}_{ptgs}}
   {\overline{S}_{gs}-\underline{S}_{gs}}
   \leq
   uc_{ptg}-sd_{p,t+1,g} \quad\forall (p,t,g,s): t<T


**Maximum fuel input limit** (``eMaxFuelLimit``)

.. math::

   \frac{f^{2^{nd}B}_{ptg_c}}
   {\overline{F}_{g_c}-\underline{F}_{g_c}}
   \leq
   uc_{ptg_c}-sd_{p,t+1,g_c} \quad\forall (p,t,g_c): t<T


**Operating ramp-up** (``eOperatingRampUp``)

For CHP units:

.. math::

   \frac{
   p^{2^{nd}B}_{ptg_c}
   +r^{BM,up}_{ptg_c}
   +r^{SRAD}_{ptg_c}
   -p^{2^{nd}B}_{p,t-1,g_c}
   -r^{BM,dw}_{p,t-1,g_c}
   }{DUR_t\,RU_{g_c}}
   \leq uc_{ptg_c}-su_{ptg_c} \quad\forall (p,t,g_c): t>1

For thermal units (boilers):

.. math::

   \frac{
   q^{2^{nd}B}_{ptg_x}
   -q^{2^{nd}B}_{p,t-1,g_x}
   }{DUR_t\,RU_{g_x}}
   \leq uc_{ptg_x}-su_{ptg_x} \quad\forall (p,t,g_x): t>1


**Operating ramp-down** (``eOperatingRampDw``)

For CHP units:

.. math::

   \frac{
   p^{2^{nd}B}_{ptg_c}
   +r^{BM,dw}_{ptg_c}
   -p^{2^{nd}B}_{p,t-1,g_c}
   -r^{BM,up}_{p,t-1,g_c}
   -r^{SRAD}_{p,t-1,g_c}
   }{DUR_t\,RD_{g_c}}
   \geq -uc_{p,t-1,g_c}+sd_{ptg_c} \quad\forall (p,t,g_c): t>1

For thermal units (boilers):

.. math::

   \frac{
   q^{2^{nd}B}_{ptg_x}
   -q^{2^{nd}B}_{p,t-1,g_x}
   }{DUR_t\,RD_{g_x}}
   \geq -uc_{p,t-1,g_x}+sd_{ptg_x} \quad\forall (p,t,g_x): t>1


**Minimum ratio between downward and upward balancing reserves** (``eReserveMinRatioDwUp``)

.. math::

   r^{BM,dw}_{ptg_c}
   \geq \underline{R}^{BM}\,r^{BM,up}_{ptg_c} \quad\forall (p,t,g_c)


**Maximum ratio between downward and upward balancing reserves** (``eReserveMaxRatioDwUp``)

.. math::

   r^{BM,dw}_{ptg_c}
   \leq \overline{R}^{BM}\,r^{BM,up}_{ptg_c} \quad\forall (p,t,g_c)


**Upward balancing energy** (``eEnergyUp``)

If Sequence 4: (reserve variables are fixed, therefore are internally treated as parameters)

.. math::

   e^{BM,up}_{ptg_c}
   =
   bm^{ind}_{ptg_c}\,
   r^{BM,up,FIXED}_{ptg_c}\,
   Act^{BM,Up}_{pt}\,
   DUR_t \quad\forall (p,t,g_c)


**Downward balancing energy** (``eEnergyDw``)

If Sequence 4: (reserve variables are fixed, therefore are internally treated as parameters)

.. math::

   e^{BM,dw}_{ptg_c}
   =
   (1-bm^{ind}_{ptg_c})\,
   r^{BM,dw,FIXED}_{ptg_c}\,
   Act^{BM,Dw}_{pt}\,
   DUR_t \quad\forall (p,t,g_c)


**SRAD activation** (``eSRADActivation``)

If Sequence 4:

.. math::

   \sum_{g_c}e^{SRAD}_{ptg_c}
   =
   r^{SRAD}_{p}\,Act^{SRAD}_{pt} \quad\forall (p,t)


**SRAD capacity** (``eSRADCapacity``)

.. math::

   \sum_{g_c}r^{SRAD}_{ptg_c}
   =
   r^{SRAD}_{p}\,Act^{SRAD}_{pt} \quad\forall (p,t): Act^{SRAD}_{pt}>0


**Electric power output** (``ePOutput``)

For load levels preceding the final start-up period:

.. math::

   \begin{aligned}
   p_{ptg_c}={}&
   \underline{P}_{g_c}
   \left(uc_{ptg_c}+su_{p,t+1,g_c}\right)
   +p^{2^{nd}B}_{ptg_c}\\
   &+\frac{
   e^{BM,up}_{ptg_c}
   +e^{SRAD}_{ptg_c}
   -e^{BM,dw}_{ptg_c}
   }{DUR_t}\\
   &+\sum_{i=2}^{DUR^{SD}_{g_c}+1}
   P^{SD}_{g_csdi}\,sd_{p,t-i+2,g_c}\\
   &+\sum_{(g_c,l)\in l2c}
   \sum_{i=1}^{DUR^{SU}_{g_cl}}
   P^{SU}_{g_clsui}\,
   su^{type}_{p,t-i+DUR^{SU}_{g_cl}+2,g_cl}
   \end{aligned} \quad\forall (p,t,g_c):
   t<T-\overline{DUR}^{SU}_{g_c}

For the final load levels, where the start-up trajectory is no longer included:

.. math::

   \begin{aligned}
   p_{ptg_c}={}&
   \underline{P}_{g_c}uc_{ptg_c}
   +p^{2^{nd}B}_{ptg_c}\\
   &+\frac{
   e^{BM,up}_{ptg_c}
   +e^{SRAD}_{ptg_c}
   -e^{BM,dw}_{ptg_c}
   }{DUR_t}\\
   &+\sum_{i=2}^{DUR^{SD}_{g_c}+1}
   P^{SD}_{g_csdi}\,sd_{p,t-i+2,g_c}
   \end{aligned} \quad\forall (p,t,g_c):
   T-\overline{DUR}^{SU}_{g_c}\leq t\leq T


**Electricity balance** (``ePBalance``)

.. math::

   \begin{aligned}
   \sum_{g_c}p_{ptg_c}
   +da^{pur}_{pt}+id^{pur}_{pt}
   ={}&D^P_t+da^{sale}_{pt}+id^{sale}_{pt}\\
   &+\frac{
   \sum_{g_c}\left(
   e^{BM,up}_{ptg_c}
   +e^{SRAD}_{ptg_c}
   -e^{BM,dw}_{ptg_c}
   \right)
   }{DUR_t}
   \end{aligned} \quad\forall (p,t)


**Maximum day-ahead purchase** (``eMaxDAPurchase``)

.. math::

   da^{pur}_{pt}
   \leq da^{ind}_{pt}\,Cap^{GCP} \quad\forall (p,t)


**Maximum intraday purchase** (``eMaxIDPurchase``)

.. math::

   id^{pur}_{pt}
   \leq da^{ind}_{pt}\,Cap^{GCP} \quad\forall (p,t)


**Maximum day-ahead sale** (``eMaxDASale``)

.. math::

   da^{sale}_{pt}
   \leq (1-da^{ind}_{pt})\,Cap^{GCP} \quad\forall (p,t)


**Maximum intraday sale** (``eMaxIDSale``)

.. math::

   id^{sale}_{pt}
   \leq (1-da^{ind}_{pt})\,Cap^{GCP} \quad\forall (p,t)


**Day-ahead sale under upward technical constraints** (``eTCUpSale``)

If Sequence 1:

.. math::

   da^{sale}_{pt}
   \geq
   (1-da^{ind}_{pt})TC^{Up}_{pt} \quad\forall (p,t):
   TC^{Up}_{pt}>0


**Day-ahead purchase under downward technical constraints** (``eTCDwPurchase``)

If Sequence 1:

.. math::

   da^{pur}_{pt}
   \geq da^{ind}_{pt}TC^{Dw}_{pt} \quad\forall (p,t):
   TC^{Dw}_{pt}>0


**Thermal power output** (``eQOutput``)

.. math::

   q_{ptg}
   =
   \underline{Q}_{g}\,uc_{ptg}
   +q^{2^{nd}B}_{ptg} \quad\forall (p,t,g)


**Steam balance per generation unit** (``eQOutBalance``)

.. math::

   q_{ptg}
   =
   \sum_{s:(g,s)\in gs}s_{ptgs}\,\delta^{H}_{gs} \quad\forall (p,t,g)


**Cofired thermal power output** (``eQCofired``)

.. math::

   q^{cof}_{ptg_c}
   =
   \sum_{(g_c,s)\in gsc}
   s^{cof}_{ptg_cs}\,\delta^{H}_{g_cs} \quad\forall (p,t,g_c): (g_c,s)\in gsc


**Steam flow** (``eSteamFlow``)

.. math::

   s_{ptgs}
   =
   \underline{S}_{gs}\,uc_{ptg}
   +s^{2^{nd}B}_{ptgs} \quad\forall (p,t,g,s)


**Steam flow commitment** (``eFlowCommit``)

.. math::

   \frac{s_{ptgs}}{\overline{S}_{gs}}
   \leq uc_{ptg} \quad\forall (p,t,g,s)


**Cofired steam flow commitment** (``eFlowCofiredCommit``)

.. math::

   \frac{s^{cof}_{ptg_cs}}{\overline{S}^{cof}_{g_cs}}
   \leq uc_{ptg_c} \quad\forall (p,t,g_c,s): (g_c,s)\in gsc


**Thermal balance per steam pressure level** (``eQBalance``)

.. math::

   \sum_g s_{ptgs}
   +\sum_{(g_c,s)\in gsc}s^{cof}_{ptg_cs}
   =
   D^Q_{ts}
   +\sum_g s^{waste}_{ptgs} \quad\forall (p,t,s)


**Maximum excess steam** (``eMaxWaste``)

.. math::

   s^{waste}_{ptgs}\leq s_{ptgs} \quad\forall (p,t,g,s)


**CHP P-Q relationship** (``ePQCurve``)

.. math::

   p^{2^{nd}B}_{ptg_c}
   +
   \frac{
   e^{BM,up}_{ptg_c}
   +e^{SRAD}_{ptg_c}
   -e^{BM,dw}_{ptg_c}
   }{DUR_t}
   =
   PQ^{slope}_{g_c}\,q^{2^{nd}B}_{ptg_c} \quad\forall (p,t,g_c)


Parameter PQ is internally built by the model as:

.. math::

   PQ^{slope}_{g_c}
   =
   \frac{
   \overline{Q}_{g_c}-\underline{Q}_{g_c}
   }{\overline{P}_{g_c}-\underline{P}_{g_c}}

**Combined heat and power output** (``eCombinedOutput``)

.. math::

   chp_{ptg_c}=p_{ptg_c}+q_{ptg_c} \quad\forall (p,t,g_c)


**Partial efficiency** (``eEfficiency``)

.. math::

   \begin{aligned}
   &p^{2^{nd}B}_{ptg_c}
   +\frac{
   e^{BM,up}_{ptg_c}
   +e^{SRAD}_{ptg_c}
   -e^{BM,dw}_{ptg_c}
   }{DUR_t}
   +q^{2^{nd}B}_{ptg_c}\\
   &\qquad\leq
   E^{slope}_{g_cls}\,f^{2^{nd}B}_{ptg_c}
   +E^{int}_{g_cls}\,uc_{ptg_c}
   \end{aligned} \quad\forall (p,t,g_c,ls)


**Fuel input** (``eFuelCost``)

For CHP units without cofiring:

.. math::

   f_{ptg_c}
   =
   \left(
   \underline{F}_{g_c}uc_{ptg_c}
   +f^{2^{nd}B}_{ptg_c}
   \right)DUR_t \quad\forall (p,t,g_c): g_c\notin gcc

For CHP units with cofiring:

.. math::

   f_{ptg_c}
   =
   \left(
   \underline{F}_{g_c}uc_{ptg_c}
   +f^{2^{nd}B}_{ptg_c}
   +\frac{q^{cof}_{ptg_c}}{E^{cof}_{g_c}}
   \right)DUR_t \quad\forall (p,t,g_c): g_c\in gcc

For boilers with cofiring:

.. math::

   f_{ptg_x}
   =
   \left(
   \frac{q_{ptg_x}}{E_{g_x}}
   +\frac{q^{cof}_{ptg_x}}{E^{cof}_{g_x}}
   \right)DUR_t \quad\forall (p,t,g_x): g_x\in gcc

For boilers without cofiring:

.. math::

   f_{ptg_x}
   =
   \frac{q_{ptg_x}}{E_{g_x}}DUR_t \quad\forall (p,t,g_x): g_x\notin gcc


**Contracted power bounded by day-ahead purchases** (``eContractedPowerDA``)

.. math::

   da^{pur}_{pt}\,MP_{ptm}\leq cp_{pm} \quad\forall (p,t,m)


**Contracted power bounded by intraday purchases** (``eContractedPowerID``)

.. math::

   id^{pur}_{pt}\,MP_{ptm}\leq cp_{pm} \quad\forall (p,t,m)


**Contracted power rule** (``ePowerRule``)

.. math::

   cp_{p,m-1}\leq cp_{pm} \quad\forall (p,m): m>1


**Hourly system revenue** (``eRevenue``)

.. math::

   \begin{aligned}
   rev_{pt}={}&
   \lambda^{DA}_{pt}DUR_t\,da^{sale}_{pt}
   +\lambda^{ID}_{pt}DUR_t\,id^{sale}_{pt}\\
   &+\lambda^{TC_{Up}}_{pt}TC^{Up}_{pt}
   +\lambda^{TC_{Dw}}_{pt}TC^{Dw}_{pt}\\
   &+\sum_{g_c}\left(
   \lambda^{BM_{ResUp}}_{pt}r^{BM,up}_{ptg_c}
   +\lambda^{BM_{ResDw}}_{pt}r^{BM,dw}_{ptg_c}
   \right)\\
   &+DUR_t\sum_{g_c}\left(
   \lambda^{BM_{EnUp}}_{pt}e^{BM,up}_{ptg_c}
   +\lambda^{BM_{EnDw}}_{pt}e^{BM,dw}_{ptg_c}
   \right)\\
   &+\lambda^{SRAD_{Res}}_{pt}r^{SRAD}_{p}
   +DUR_t\lambda^{SRAD_{Act}}_{pt}
   \sum_{g_c}e^{SRAD}_{ptg_c}
   \end{aligned} \quad\forall (p,t)

**Hourly operational cost** (``eOpCost``)

.. math::

   \begin{aligned}
   c^{op}_{pt}={}&
   \sum_g C^f_{ptg}f_{ptg}
   +\sum_{(g_c,l)\in l2c}C^{SU}_{g_cl}su^{type}_{ptg_cl}\\
   &+\sum_{g_x}C^{SU}_{g_x}su_{ptg_x}
   +\sum_g C^{SD}_{g}sd_{ptg}\\
   &+C^{Cooling}DUR_t
   \sum_{(g,s)\in gs}s^{waste}_{ptgs}\\
   &+C^{CO_2}\sum_g ER^{CO_2}_{g}f_{ptg}
   \end{aligned} \quad\forall (p,t)


**Total operational cost** (``eTotalOpCost``)

.. math::

   c^{op}=\sum_{(p,t)}c^{op}_{pt}


**Total electricity bill cost** (``eTotalBillCost``)

.. math::

   \begin{aligned}
   c^{pm}={}&
   \Bigg[
   \sum_{(p,t)}C^{DA}_{pt}DUR_t\,da^{pur}_{pt}
   +\sum_{(p,t)}C^{ID}_{pt}DUR_t\,id^{pur}_{pt}\\
   &+\sum_{(p,m)}C^{GCP}_{pm}cp_{pm}
   \Bigg](1+SET)(1+VAT)
   \end{aligned}


**Total system revenue** (``eTotalRevenue``)

.. math::

   rev=\sum_{(p,t)}rev_{pt}


**Total system cost** (``eTotalCost``)

.. math::

   c=c^{op}+c^{pm}-rev


**Objective function** (``eObjFunction``)

.. math::

   \min c



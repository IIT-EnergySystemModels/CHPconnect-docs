==============
Output results
==============

The optimisation results are provided in csv files. These files contain the operating
schedules, cost summary and grid connection capacity design results.
They can be imported into spreadsheet software or processed using programming tools for further analysis.

The csv files used for outputting the model results are briefly described as follows:

1. ``CHPconnect_Result_01_OperationSummary``

This file contains all hourly operational results with their respective units.

2. ``CHPconnect_Result_02_CostsSummary``

This file contains all cost (negative) and revenue (positive) results in [EUR].

3. ``CHPconnect_Result_03_ContractedPower``

==========  =============  ===========  ======================================
Identifier  Identifier     Header       Description
==========  =============  ===========  ======================================
Period      Market period  ContractedP  Contracted power by market period [MW]
==========  =============  ===========  ======================================

4. Additionally, the model generates plots showing the piecewise linear approximation of the partial efficiency curve for each cogeneration unit considered.

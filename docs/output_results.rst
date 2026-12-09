==============
Output results
==============

The csv files used for outputting the model results are briefly described as follows:

File ``CHPconnect_Result_01_OperationSummary``

==========  ==========  ==========  =========  ===========================
Identifier  Identifier  Identifier  Header     Description
==========  ==========  ==========  =========  ===========================
Period      Scenario    Load level  Generator  Commitment decision [p.u.]
==========  ==========  ==========  =========  ===========================

File ``CHPconnect_Result_02_CostsSummary``

==========  ==========  ==========  =========  ===========================
Identifier  Identifier  Identifier  Header     Description
==========  ==========  ==========  =========  ===========================
Period      Scenario    Load level  Generator  Commitment decision [p.u.]
==========  ==========  ==========  =========  ===========================

File ``CHPconnect_Result_03_ContractedPower``

==========  =============  ===========  ===========================
Identifier  Identifier     Header       Description
==========  =============  ===========  ===========================
Period      Market period  ContractedP  Contracted power by market period [MW]
==========  =============  ===========  ===========================

Additionally, the model generates plots showing the piecewise linear approximation of the partial efficiency curve for
each cogeneration unit modelled.
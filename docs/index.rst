.. CHPconnect documentation master file, created by
   sphinx-quickstart on Tue Dec  1 15:31:31 2026.

=============================================================
CHPconnect - *Integrating CHP units into electricity markets*
=============================================================

Welcome to the documentation of **CHPconnect**.

**CHPconnect** is a deterministic optimization model that determines the operation of combined heat and power (CHP)
units across multiple electricity markets. It is designed to be accessible to users, providing a clear, step-by-step
workflow.

It minimizes the net cost of a given CHP installation while meeting electricity and steam demand and respecting the plant's technical limits. It covers the following markets and services:

* Day-ahead market
* Intraday market
* aFRR (automatic frequency restoration reserve, balancing market)
* Technical constraints (grid and system-related redispatch)
* SRAD (Servicio de respuesta activa de la demanda)

The documentation provides information on the model characteristics,
installation, input data, mathematical formulation, execution and
interpretation of results.

**CHPconnect** has been developed at the `Institute for Research in Technology (IIT) <https://www.iit.comillas.edu/index.php.en>`_
of the `Comillas pontifical University <https://www.comillas.edu/en>`_

Contact: `jgutierrez@comillas.edu <mailto:jgutierrez@comillas.edu>`_

`CHPconnect GitHub repository <https://github.com/IIT-EnergySystemModels/CHPconnect>`_

.. toctree::
   :maxdepth: 2
   :caption: Contents

   introduction
   installation
   input_data
   formulation
   output_results
   contact


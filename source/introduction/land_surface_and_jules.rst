.. _land-surface-and-jules:

Land Surface and JULES
======================

The land surface plays an important role in weather and climate prediction by controlling exchanges of heat, moisture, momentum and carbon between the land and atmosphere.

In LFRic Atmosphere, these exchanges are calculated by the Joint UK Land Environment Simulator (`JULES
<https://github.com/MetOffice/jules>`_), an active model component that simulates how the land surface responds to
changing atmospheric conditions.

JULES is not simply a static dataset providing boundary conditions to the atmosphere. It continuously calculates land surface processes and exchanges information with the atmosphere as the model runs. The land surface supplies fluxes of momentum, heat, moisture, and carbon to the atmosphere, and responds to atmospheric forcing in return. Changes in soil moisture, snow cover and vegetation, for example, can influence near-surface temperature, humidity and atmospheric development.

Where does JULES fit within LFRic?
----------------------------------

LFRic Atmosphere is part of a wider Momentum Framework, which brings together components representing different parts of the Earth system. JULES is the land surface model used within LFRic Atmosphere. It is developed by a wider scientific community, including the Met Office, the UK Centre for Ecology & Hydrology (UKCEH), and collaborating research partners.

In coupled LFRic configurations, JULES runs within the LFRic Atmosphere executable. This means that land surface processes are calculated as part of the atmosphere-land model, rather than by a separate executable. 

Other Earth system components are coupled differently. For example, the NEMO ocean model and TRIP river-routing model run as separate executables and exchange information with LFRic Atmosphere through the OASIS3-MCT coupler.

JULES can also be run independently as a standalone land surface model, driven by meteorological data rather than
being directly coupled to an atmospheric model.

How does JULES work?
--------------------

JULES uses information about atmospheric conditions and the land surface to simulate the physical processes that control exchanges between the land and atmosphere.

The meteorological information supplied to JULES is known as **atmospheric forcing**. This describes the atmospheric conditions that drive land surface processes, including:

* Air temperature and humidity.
* Precipitation (rainfall and snowfall).
* Incoming shortwave and longwave radiation.
* Wind speed and atmospheric pressure.

When JULES runs as part of LFRic Atmosphere, this information is provided by the atmospheric model. When running standalone,  JULES instead uses forcing data from observations or other meteorological datasets.

JULES also requires information describing the initial state and characteristics of the land surface, such as soil moisture, soil temperature, vegetation properties and snow cover. Using these inputs, JULES calculates a range of interacting land surface processes, including:

* **Surface energy and momentum exchanges:** radiation, surface temperature, evaporation and turbulent fluxes.
* **Snow and soil processes:** snow accumulation and melt, soil temperature, soil moisture and water movement.
* **Vegetation processes:** transpiration, photosynthesis, vegetation dynamics and carbon exchange.
* **Surface hydrology:** throughfall, canopy water, infiltration and surface runoff.

These processes determine the exchanges of energy, water, momentum and carbon between the land and atmosphere, which can influence the evolution of weather and climate.

Representing different land surface types
-----------------------------------------

The land surface is not uniform. A single atmospheric grid box may contain several different surface types, such as forests, grassland, urban areas and bare soil. JULES represents this variation using a **tile-based approach**, where each grid box is divided into different surface types according to their fractional coverage.

By default, JULES uses nine surface tiles:

* **Five vegetated tiles:** broadleaf trees, needleleaf trees, C3 grass, C4 grass and shrubs.
* **Four non-vegetated tiles:** urban, inland water, bare soil and land ice.

Each tile calculates its own fluxes of heat, moisture and momentum, reflecting the different physical properties of each surface type. The individual tile fluxes are then weighted by their fractional coverage of each tile to calculate the average exchanges for the grid box, which are passed back to the atmosphere. This allows JULES to represent the effects of different land surfaces on atmospheric conditions without requiring the atmospheric grid to resolve every individual surface feature.


.. _fig-intro-jules-surface-processes:

.. figure:: /_static/1/jules_surface_processes.png
   :width: 650px
   :alt: JULES surface process schematic showing heat, water, carbon, momentum, radiation, precipitation, evaporation, and different land surface types

   JULES represents exchanges between the atmosphere and different land surface tiles, including vegetated, urban, wetland,
   snow-covered, and bare-soil surfaces. Source: `JULES website
   <https://jules.jchmr.org/about>`_, `JULES model description diagram
   <https://jules.jchmr.org/sites/default/files/2023-06/jules-model-description.png>`_.

Why does JULES matter for LFRic Atmosphere?
------------------------------------------

JULES provides the evolving land surface conditions and surface fluxes needed by LFRic Atmosphere. For example, soil moisture influences how available energy is divided between evaporation and surface heating. This affects near-surface temperature and
humidity, which can subsequently influence atmospheric processes. Similarly, changes in snow cover or vegetation can alter the surface reflectivity (albedo), affecting the amount of solar radiation absorbed by the land.


The key point is that **JULES and the atmosphere interact throughout the simulation**. Land surface conditions influence the atmosphere, while atmospheric conditions drive changes in the land surface. Understanding this interaction is important when
configuring, running and interpreting LFRic Atmosphere simulations.


Further resources
-----------------

The JULES model description papers provide the scientific background:

* Best et al. (2011) [Best_et_al_2011]_, model description Part 1: energy and
  water fluxes.
* Clark et al. (2011) [Clark_et_al_2011]_, model description Part 2: carbon
  fluxes and vegetation dynamics.

See also:

* H. S. Rumbold et al. (2023), `Assessing methods for representing soil
  heterogeneity through a flexible approach within the Joint UK Land
  Environment Simulator (JULES) at version 3.4.1
  <https://gmd.copernicus.org/articles/16/1875/2023/>`_ section 2.1 for
  further scheme description.


The `JULES user documentation <https://metoffice.github.io/jules/latest/>`_ and
`JULES external website <http://jules.jchmr.org/>`_ provide further details.

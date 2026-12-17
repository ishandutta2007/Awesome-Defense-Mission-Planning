# Awesome-Defense-Mission-Planning

# Top Defense Mission Planning Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Joint Mission Planning, Ground Control Stations (GCS), 3D Geospatial & Terrain Routing, Wargaming Simulation, Logistics & Operational Tasking*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Defense Mission Planning**. These tools orchestrate multi-domain mission execution, autonomous UAV/UGV waypoint routing, 3D terrain viewshed and line-of-sight analysis, aviation flight planning, discrete-event logistics simulation, tactical situational awareness (COP), and collaborative operational task management across defense, aerospace, and emergency response teams.

**Examples** include Palantir Mission Planning, Anduril Lattice, Shield AI, Esri ArcGIS, ForeFlight, Jeppesen, Simio, AnyLogic, Monday.com, and Asana (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, unmanned ground control stations (QGroundControl / Mission Planner), 3D terrain and GIS routing (QGIS / CesiumJS), operational simulation, and self-hosted task orchestration — ideal for mission planners, defense software engineers, aerospace/UAV operators, and logistics analysts.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Mission Planning (Gotham & Gaia)](https://palantir.com)**  
  Collaborative geospatial mission planning platform allowing commanders and operators to synchronize multi-domain assets, model terrain constraints, manage intelligence overlays, and execute real-time operational plans.

- **[Anduril Lattice OS](https://anduril.com)**  
  Autonomous mission command-and-control platform enabling operators to task unmanned air, ground, and maritime systems, define dynamic geofences, and coordinate multi-asset missions in real time.

- **[Shield AI (Hivemind Mission Autonomy)](https://shield.ai)**  
  Autonomous mission planning and execution software empowering drones and defense aircraft to dynamically re-plan routes and execute complex objectives in GPS- and communications-denied environments.

- **[Esri ArcGIS Defense & Military Tools](https://esri.com)**  
  Comprehensive enterprise geospatial intelligence (GEOINT) and mission planning suite providing 3D terrain analysis, viewshed/line-of-sight modeling, mobility corridors, and tactical symbology (MIL-STD-2525).

- **[ForeFlight Military Flight Bag](https://foreflight.com)**  
  Integrated electronic flight bag (EFB) and tactical aviation mission planning platform offering military charting, low-level route planning, airspace hazard overlays, and performance calculations.

- **[Jeppesen Military Solutions (Boeing)](https://jeppesen.com)**  
  Global aeronautical navigation data, military mission planning software, and flight dispatch suite supporting air mobility, tanker rendezvous, and tactical route optimization.

- **[Simio](https://simio.com)**  
  3D object-oriented discrete-event simulation and digital twin platform used in defense logistics, supply-chain sustainment, and base-operations capacity planning under uncertainty.

- **[AnyLogic](https://anylogic.com)**  
  Multi-method simulation modeling platform combining agent-based, discrete-event, and system dynamics modeling for military logistics, troop movement, and theater-level operational planning.

- **[Monday.com (Enterprise / Gov)](https://monday.com)**  
  Cloud work operating system and visual project tracker used by operations and engineering teams to coordinate cross-functional timelines, resource allocation, and readiness checklists.

- **[Asana (Enterprise / Gov)](https://asana.com)**  
  Collaborative work management and operational planning platform enabling teams to structure complex multi-stage programs, dependencies, milestones, and status reporting.

## Open-Source GitHub Projects

- **[QGroundControl](https://github.com)**  
  Flagship open-source cross-platform Ground Control Station (GCS) and mission planner for PX4 and ArduPilot drones, featuring 3D waypoint editing, survey grid generation, geofencing, and live telemetry.

- **[Mission Planner](https://github.com)**  
  Full-featured open-source ground control station and mission planning suite for ArduPilot vehicles supporting autonomous terrain-following waypoints, rally points, and hardware-in-the-loop simulation.

- **[ATAK / FreeTAKServer (Team Awareness Kit Ecosystem)](https://github.com)**  
  Open-source tactical situational awareness and mission coordination platform supporting Cursor-on-Target (CoT) map markers, route planning, geofences, and real-time blue-force tracking.

- **[QGIS](https://github.com)**  
  Leading open-source Geographic Information System (GIS) for mission terrain analysis, Digital Elevation Model (DEM) viewshed calculation, least-cost path routing, and NATO/MIL-STD symbology rendering.

- **[CesiumJS](https://github.com)**  
  Open-source 3D geospatial globe and map engine widely used in defense mission planners to visualize 3D terrain, line-of-sight cones, airspace corridors, and time-dynamic vehicle trajectories.

- **[GRASS GIS](https://github.com)**  
  Powerful open-source geospatial modeling and spatial analysis engine offering advanced visibility/viewshed computation, hydrological modeling, and off-road mobility cost-surface routing.

- **[OpenRouteService](https://github.com)**  
  Open-source multi-modal routing and logistics engine built on OpenStreetMap supporting custom vehicle profiles, isochrone reachability polygons, and convoy route optimization.

- **[Valhalla](https://github.com)**  
  High-performance open-source routing engine written in C++ featuring dynamic costing models, elevation-aware routing, time-distance matrices, and tiled graph updates for offline deployment.

- **[OpenCPN](https://github.com)**  
  Popular open-source maritime chart plotter and voyage planning software supporting ENC/RNC nautical charts, AIS vessel tracking, weather routing, and tactical waypoint navigation.

- **[Gazebo](https://github.com)**  
  Open-source 3D robotics and multi-domain mission simulator enabling defense engineers to test autonomous drone, rover, and sensor mission plans in realistic physics environments before field deployment.

- **[SimPy](https://gitlab.com)**  
  Process-based discrete-event simulation framework in Python widely used to model military supply chains, maintenance queues, sortie generation rates, and operational logistics.

- **[Mesa](https://github.com)**  
  Open-source agent-based modeling (ABM) framework in Python for simulating multi-agent tactical behaviors, swarm coordination, and emergent operational scenarios.

- **[OR-Tools (Google)](https://github.com)**  
  Industry-leading open-source combinatorial optimization suite for solving complex mission scheduling, vehicle routing problems (VRP), aerial refueling assignments, and resource allocation.

- **[Timefold Solver (formerly OptaPlanner)](https://github.com)**  
  Open-source constraint satisfaction and planning engine in Java/Python for optimizing crew rosters, maintenance schedules, fleet routing, and multi-constraint mission timelines.

- **[Plane](https://github.com)**  
  Modern, self-hosted open-source project and operational task management platform offering Kanban boards, sprint cycles, timelines, and modular issue tracking as an alternative to Asana/Monday.com.

- **[Focalboard](https://github.com)**  
  Open-source, self-hosted project management and operational coordination workspace built for air-gapped and sovereign teams needing structured boards, tables, and calendars.

- **[OpenProject](https://github.com)**  
  Comprehensive open-source project and program management suite featuring interactive Gantt charts, work breakdown structures (WBS), resource planning, and milestone tracking.

- **[Vikunja](https://github.com)**  
  Lightweight, self-hosted open-source task and operational checklist platform supporting Gantt timelines, Kanban boards, and fine-grained team permissions.

- **[milsymbol](https://github.com)**  
  Pure JavaScript open-source library for rendering standardized NATO APP-6 and US MIL-STD-2525 military unit, equipment, and tactical graphic symbols on mission maps.

- **[Kepler.gl](https://github.com)**  
  High-performance open-source WebGL geospatial visualization tool for analyzing large-scale historical mission tracks, logistics flows, and regional activity heatmaps.

### Additional Strong Open-Source Options

- **[OSRM (Open Source Routing Machine)](https://github.com)** — Ultra-fast C++ routing engine for shortest-path road network calculations and convoy distance matrices.
- **[JSBSim](https://github.com)** — Open-source, multi-platform 6-DoF flight dynamics model (FDM) used to simulate fixed-wing aircraft performance and fuel burn during flight planning.
- **[PostGIS](https://github.com)** — Spatial database extender for PostgreSQL enabling complex 3D geofencing, corridor intersections, and proximity queries for mission backends.

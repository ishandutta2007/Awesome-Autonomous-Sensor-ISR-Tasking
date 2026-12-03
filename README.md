# Awesome-Autonomous-Sensor-ISR-Tasking

# Awesome Autonomous Sensor & ISR Tasking [![Awesome](https://awesome.re)](https://awesome.re)



Top Autonomous Sensor ISR Tasking (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source autonomous sensor & ISR (Intelligence, Surveillance, and Reconnaissance) tasking software, unmanned autonomous vehicle & swarm flight stacks (PX4 / ArduPilot / ROS 2 alternatives), Tactical C2 & situational awareness consoles (ATAK / OpenTAK / QGroundControl), satellite orbit & sensor collection scheduling engines (Orekit / Skyfield / SatNOGS), geospatial & overhead imagery AI analytics (TorchGeo / Raster Vision / CesiumJS), and commercial SaaS & defense platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Autonomous UAV, USV & Multi-Domain Swarm Control Stacks (Shield AI / Saronic Alternatives)](#autonomous-uav-usv--multi-domain-swarm-control-stacks-shield-ai--saronic-alternatives)

  - [Tactical Command & Control (C2), Sensor Fusion & Ground Control Stations (Lattice Alternatives)](#tactical-command--control-c2-sensor-fusion--ground-control-stations-lattice-alternatives)

  - [Satellite Orbit Propagation, Pass Prediction & EO/SAR Sensor Tasking Engines](#satellite-orbit-propagation-pass-prediction--eosar-sensor-tasking-engines)

  - [Overhead Geospatial Imagery, SAR & Full-Motion Video (FMV) AI Analytics](#overhead-geospatial-imagery-sar--full-motion-video-fmv-ai-analytics)

  - [RF Spectrum Sensing, SDR Signal Intelligence & Maritime/Aviation Tracking (HawkEye 360 / Spire Alternatives)](#rf-spectrum-sensing-sdr-signal-intelligence--maritimeaviation-tracking-hawkeye-360--spire-alternatives)

  - [3D Geospatial Visualization, Mission Planning & Telemetry Standards](#3d-geospatial-visualization-mission-planning--telemetry-standards)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Autonomous UAV, USV & Multi-Domain Swarm Control Stacks (Shield AI / Saronic Alternatives)



* [PX4 Autopilot](https://px4.io) - Leading open-source flight control software for drones, VTOLs, rovers, and autonomous surface vessels supporting offboard mission tasking, obstacle avoidance, and MAVLink telemetry. ([Source Code](https://github.com))

* [ArduPilot](https://ardupilot.org) - Trusted, versatile open-source unmanned vehicle autopilot suite supporting multi-copters, fixed-wing aircraft, unmanned surface vehicles (USVs), and autonomous submarines (UUVs). ([Source Code](https://github.com))

* [ROS 2 (Robot Operating System) & Nav2](https://ros.org) - Industry-standard open-source robotics middleware and autonomous navigation stack powering multi-sensor fusion, SLAM, and dynamic ISR waypoint tasking. ([Source Code](https://github.com))

* [Aerostack2](https://github.io) - Open-source multi-UAV autonomous flight framework built on ROS 2 for coordinated aerial swarm tasking, sensor payloads, and mission execution. ([Source Code](https://github.com))

* [MOOS-IvP](https://mit.edu) - Open-source C++ autonomy software suite developed at MIT and Oxford for autonomous marine surface and underwater vehicles (ASVs/AUVs) executing collaborative ISR behaviors. ([Source Code](https://github.com))

* [MRS UAV System](https://github.com) - Open-source multi-robot aerial autonomy system engineered for GPS-denied navigation, onboard LiDAR/vision sensor fusion, and swarm coordination.



### Tactical Command & Control (C2), Sensor Fusion & Ground Control Stations (Lattice Alternatives)



* [FreeTAKServer & OpenTAKServer](https://opentakserver.io) - Open-source Python tactical server implementations for the Android Team Awareness Kit (ATAK/WinTAK/iTAK), providing real-time Cursor-on-Target (CoT) sensor tracking, video streaming, and mission tasking. ([Source Code](https://github.com))

* [QGroundControl](http://qgroundcontrol.com) - Full-featured open-source Ground Control Station (GCS) providing autonomous mission planning, camera/gimbal sensor triggering, and multi-vehicle telemetry for MAVLink drones. ([Source Code](https://github.com))

* [Stone Soup (DSTL)](https://readthedocs.io) - Open-source Python framework developed by the UK Defence Science and Technology Laboratory for multi-sensor tracking, Kalman filtering, sensor fusion, and sensor management/tasking. ([Source Code](https://github.com))

* [MAVSDK](https://mavlink.io) - Open-source multi-language SDK (C++, Python, Go, Rust, Java) enabling programmatic autonomous drone and sensor payload tasking over MAVLink. ([Source Code](https://github.com))



### Satellite Orbit Propagation, Pass Prediction & EO/SAR Sensor Tasking Engines



* [Orekit](https://orekit.org) - Low-level open-source space flight dynamics library written in Java providing precise orbit propagation, ground-station visibility windows, and satellite sensor field-of-view tasking. ([Source Code](https://orekit.org))

* [Skyfield](https://rhodesmill.org) - High-precision open-source astronomy and satellite orbit propagation library in Python for computing TLE/SGP4 passes and sensor look-angles. ([Source Code](https://github.com))

* [SatNOGS (Libre Space Foundation)](https://satnogs.org) - Global open-source network of automated ground stations and observation scheduling software for tasking satellite RF downlinks. ([Source Code](https://gitlab.com))

* [Basilisk](https://hanspeterschaub.info) - Open-source astrodynamics and spacecraft simulation framework for modeling agile satellite attitude slewing and autonomous imaging schedules. ([Source Code](https://github.com))



### Overhead Geospatial Imagery, SAR & Full-Motion Video (FMV) AI Analytics



* [TorchGeo (Microsoft)](https://readthedocs.io) - Open-source PyTorch domain library providing datasets, samplers, transforms, and pre-trained foundation models for multispectral, hyperspectral, and Synthetic Aperture Radar (SAR) imagery. ([Source Code](https://github.com))

* [Raster Vision (Azavea / Element 84)](https://rastervision.io) - Open-source Python framework for building deep learning computer vision pipelines (object detection, semantic segmentation, chip classification) on satellite and aerial imagery. ([Source Code](https://github.com))

* [GDAL (Geospatial Data Abstraction Library)](https://gdal.org) - Foundational open-source translator library for raster and vector geospatial data formats, orthorectification, and sensor metadata processing. ([Source Code](https://github.com))

* [Ultralytics YOLO + SAHI (Slicing Aided Hyper Inference)](https://github.com) - Open-source sliced inference framework enabling high-accuracy small-object detection (vehicles, vessels, aircraft) in ultra-high-resolution overhead imagery and FMV.

* [MISB ST 0601 / KLV Parsers (`klvdata`)](https://github.com) - Open-source Python library for decoding STANAG 4609 / MISB Key-Length-Value (KLV) sensor metadata embedded in tactical Full-Motion Video (FMV) streams.



### RF Spectrum Sensing, SDR Signal Intelligence & Maritime/Aviation Tracking (HawkEye 360 / Spire Alternatives)



* [GNU Radio](https://gnuradio.org) - Industry-standard open-source Software-Defined Radio (SDR) toolkit for real-time RF signal processing, modulation classification, and automated spectrum monitoring. ([Source Code](https://github.com))

* [gr-iridium & Dump1090 / readsb](https://github.com) - Open-source SDR decoders for ingesting live ADS-B aviation transponders, L-band satellite bursts, and RF telemetry feeds.

* [AIS-catcher](https://github.com) - High-performance multi-channel open-source AIS receiver for tracking global maritime vessel movements via SDR and network streams.



### 3D Geospatial Visualization, Mission Planning & Telemetry Standards



* [CesiumJS](https://cesium.com) - Leading open-source JavaScript library for creating 3D globes and 2D maps, widely used for visualizing satellite orbits, sensor footprints, UAV flight paths, and real-time ISR tracks. ([Source Code](https://github.com))

* [Kepler.gl](https://kepler.gl) - High-performance open-source geospatial analysis toolbox built on deck.gl for rendering millions of spatio-temporal tracks and sensor detections. ([Source Code](https://github.com))

* [STAC (SpatioTemporal Asset Catalog) Ecosystem](https://stacspec.org) - Open-source specification and API tooling (`stac-fastapi`, `pystac`) standardizing how satellite, SAR, and aerial sensor captures are indexed and queried. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global Intelligence, Surveillance, and Reconnaissance (ISR) market is estimated at **$26.9B–$57.7B** in 2025–2026 (with the airborne and autonomous ISR sub-segment accounting for ~$16.4B–$34.8B). The sector is **concentrated** at the top tier—dominated by major defense primes and a few well-funded defense-tech platforms—while remaining **moderately fragmented** in specialized AI analytics, COTS sensors, and tactical edge software.

| Platform | Description | Starting Tier Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Palantir Automatic Sensor Tasking (MetaConstellation & Gotham/AIP)](https://palantir.com) | Enterprise defense and intelligence platform orchestrating autonomous cross-cueing and tasking across commercial and government satellites, drones, and edge sensors with AI object detection. | Enterprise contracts (US commercial avg. ~$5.7M/yr; no public self-serve tier) | No self-serve free tier; 1-to-5-day AIP Bootcamp PoC workshop using client data | ~$410B–$420B market cap (~$4.5B 2025 rev; ~$7.6B–$8.15B 2026E rev) |
| [Anduril Lattice OS](https://anduril.com) | AI-powered autonomous Command & Control (C2) operating system fusing multi-domain sensor data (radar, EO/IR, RF, sonar) to task unmanned autonomous assets at the tactical edge. | Defense/government contracts (e.g., multi-million task orders starting ~$163M base) | No self-serve free tier or public trial; gated behind defense procurement & pilot programs | $61B Series H valuation ($90B–$100B secondary; ~$2.2B 2025 rev) |
| [Shield AI Hivemind](https://shield.ai) | AI pilot and enterprise autonomy stack enabling aircraft, drones, and swarms to execute dynamic ISR and tactical missions without GPS, communications, or human operators. | Enterprise OEM licensing & OTA defense contracts (multi-million dollar programs) | No self-serve free tier or public trial; gated behind defense/OEM evaluation agreements | $12.7B Series G valuation (~$300M 2025 rev; $540M+ 2026E rev) |

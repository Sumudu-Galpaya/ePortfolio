## Analysis and Modeling
<div style="color: #1a5277; font-size: 22px;">
Analysing the efficacy of fuzzy logic in overlay analysis: A case study of landslide susceptibility mapping in Sri Lanka
</div>
This study investigates how effective fuzzy logic overlay analysis is for mapping landslide susceptibility in a landslide-prone catchment. Its objectives were to identify the conditioning factors for landslides, to develop a susceptibility map using the fuzzy approach, and to validate that map against an existing landslide zonation map using a confusion matrix. Seven factors (elevation, slope, aspect, rainfall, lithology, distance to roads, and NDVI) were fuzzified and weighted in ArcGIS Pro, then combined using five fuzzy overlay operators. Only the Sum and Or outputs were suitable for validation, and Fuzzy Sum performed better, with an overall accuracy of 48.9% and a Kappa of 0.143. The study concludes that fuzzy logic shows potential but needs refinement to give reliable results.

[Research_Proposal](/projects/projects/Analysis_Modeling/1. Research_proposal.pdf)

[Landslide_Susceptibility_Mapping_with_Fuzzy_logic](/projects/projects/Analysis_Modeling/2. Landslide_susceptibility_mapping_with_Fuzzy_overlay.pdf)

## Spatial Data Infrastructure(SDI)
<div style="color: #1a5277; font-size: 22px;">
Interactive Dashboard of Austria's Higher Education Landscape
</div>
This project addresses the lack of a service that lets prospective students explore and compare Austria's higher education offerings geographically and thematically. Its objectives were to map higher education institutions, provide filters by level of study, field, language and location, display a list of matching programmes, and build two dashboard versions supported by a reusable data service. Open data on Austrian courses was cleaned, geocoded and shared as a feature service through a PostgreSQL database and ArcGIS Pro. The data fed one custom-coded dashboard (Leaflet, OpenStreetMap, JavaScript) and one ArcGIS Enterprise dashboard. The custom version offers full control and free tools but needs technical skills and maintenance, while the ArcGIS version is easier to build and maintain but depends on costly licensing and the provider.

[Project_Proposal](/projects/projects/SDI/1.Project_proposal.docx)  

[Work_Packages](/projects/projects/SDI/2.Work_Packages.pptx)

[Gantt_Chart](/projects/projects/SDI/3.Gantt_Chart.xlsx)

[Meta_Data](/projects/projects/SDI/4.Project_metadata.html)

[Austria´s_Higher_Education_Landscape_Dashboard_Report](/projects/projects/SDI/5.Final_Report.docx)

## Application Development
<div style="color: #1a5277; font-size: 22px;">
Web page development with an interactive map to represent the geographic distribution of National Schools in Sri Lanka
</div>
This project developed an interactive web page to address the lack of publicly accessible maps showing where national schools are located in Sri Lanka. Its objectives were to summarise the school system, display national schools on an interactive map, and provide filters and pop-up details for each school. Built with Leaflet JS and Python Django, the page lets users filter schools by province, district, zone and division. Because geocoding failed for many addresses, the map covers only a limited set of schools, but the setup can be expanded with more data.

[Project_Proposal](/projects/projects/App_Dev/1.Project Proposal.pdf)

[Project_Report](/projects/projects/App_Dev/2.Sri_Lanka´s_National_School_Distribution.pdf)

## Integrated Interactive Project(IP3)
<div style="color: #1a5277; font-size: 22px;"> 
Land Cover Informed Spatial Uncertainty Visualization in SAR Backscatter Based Flood Maps for Disaster Response
</div>
This study addresses the limits of binary flood maps derived from Sentinel-1 SAR imagery by quantifying and visualizing spatial uncertainty for a 2019 flood event in Pibor Post, South Sudan. Its objectives were to derive per-pixel uncertainty from the distance of backscatter values to an Otsu-based threshold, stratify it by ESA land cover classes, and present it in simple, intuitive maps for humanitarian decision-makers. Built-up areas and bare/sparse vegetation showed the highest uncertainty, followed by tree cover, while permanent water bodies showed the lowest. The study also found spatial shifts in the flood mask between SRTM and Copernicus DEMs, and omission errors that remain even in areas classed as certainly flooded. Because it covers only one event without statistical validation, further testing is needed, but the workflow shows how land-cover-aware uncertainty can make flood maps more transparent.

[IP3_Presentation](/projects/projects/IP3/1.IP3_Presentation.pdf)

[IP3_Report](/projects/projects/IP3/2.Flood_Uncertainty_Mapping_With_Sentinel_2_Images.pdf)
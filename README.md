# eDNAmap
A Web Tool and Databases for eDNA Metabarcoding in the Northwestern Pacific and Beyond

> **🆕 New in v1.0.4: Species detection around Japan lets you instantly view precomputed detection maps for 721 teleost species from 19 projects by selecting a species from the dropdown. Japanese common names are also displayed where available.**

---

## Features

- Map the sampling locations where a species was detected.
- Compare species composition among sampling locations using built-in datasets or your own uploaded species/ASV tables.
- Look up marine, brackish-water, and freshwater habitat records for a list of fish scientific names using FishBase data.

---

## Online analysis tools

viento (Flask, medium speed)<br>
[https://orthoscope.jp/eDNAmap](https://orthoscope.jp/eDNAmap)<br>
(Since 23 July 2025)

os3 (Flask, slow speed)<br>
[https://opensci.aori.u-tokyo.ac.jp/oeDNAmap/](https://opensci.aori.u-tokyo.ac.jp/oeDNAmap/?v=os3-flask-20261001)<br>
(Since 1 October 2026)

---
## Instruction　　　
[https://fish-evol.org/eDNAmap_instruction/index.html](https://fish-evol.org/eDNAmap_instruction/index.html)   

<!-- 
---

## Deployment and Maintenance

### uWSGI Restart Script

To restart the uWSGI server and clear Python cache files, use the provided script:   
bash restart_uwsgi.sh   
This script performs the following steps:   
Deletes all .pyc files in the project directory.   
Stops uWSGI using the PID file (/tmp/eDNAmap.pid) if it exists.   
Kills any remaining uWSGI processes as a fallback.   
Restarts uWSGI using the wsgi.ini configuration file.   
Log output can be checked at /var/log/uwsgi/eDNAmap.log.   
-->

---
## Citation
Inoue J, et al. 2026. eDNAmap: A Metabarcoding Web Tool for Comparing Marine Biodiversity, With Special Reference to Teleost Fish. Molecular Ecology Resources 26: e70066. doi: https://doi.org/10.1111/1755-0998.70066


---
## Contact 
Email: [_jinoueATg.ecc.u-tokyo.ac.jp_](http://www.fish-evol.org/index_eng.html)
<br />  

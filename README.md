# Overview
You will work together on a "Dream Big" imaginary project: a creative technology idea that uses AI to solve a real-world community problem.

This is NOT your final capstone project! The goal is to practice teamwork, communication, and role collaboration before selecting your final project.

# 1. Team Agreement & Working Style

Before jumping into roles, align on how your team will operate:
* **Primary Communication Channel:** Microsoft Teams
* **Weekly Meeting Schedule:** Tuesdays and Thursdays between the time of 12:00 - 12:45PM 
* **Response Expectation:** reply to messages within 24 hours on weekend and 48 hours on weekdays 

# 2. Roles & Contribution Profiles

Assign one primary role per member:
* **Project Manager:** Organizes tasks, deadlines, and team communication.  Hamza Hassan
* **Technical Lead:** Guides architecture, tech stack, and technical risk assessment.  Steve Tinoco
* **Developer:** Focuses on implementation strategy and prototyping feasibility Joachin Keptot
* **Documentation Lead:** Manages repository structure, reports, and presentation design. Jose Lopez


### Member Profiles

*(Complete one block per team member)*

* **Name:** Jose Lopez
* **Assigned Role:** Documentation Lead
* **Technical/Professional Strengths:**
  1. Good with time management
  2. Comfortable with working with python
* **Skill to Improve This Semester:** Work on my communication skills
* **Preferred Working Style:** I prefer to work asynchronously and in the evening or day.

* **Name:** Joachin Keptot

* **Assigned Role:** Full-Stack / ML Engineer (spans front-end React work and ML/data science)
* **Technical/Professional Strengths:**
  1. Full-stack development (React, JavaScript/TypeScript, Python, SQL, Git) — built an NLP recommendation system during his Verdant-Limited internship and has shipped full-stack projects like RoomMap Ops
  2. Applied ML/data science (PyTorch, Gradient Boosting) — placed well on a Kaggle competition (Ames Housing, R²~0.89) and has research experience on a machine-learning-driven diagnostics project at CU Anschutz
* **Skill to Improve This Semester:** Deployment/DevOps, ML technique, software Engineer 
* **Preferred Working Style:** Meetings to communicate, own time and no set schedule 

* **Name:** Steve Tinoco

* **Assigned Role:** Technical Lead
* **Technical/Professional Strengths:**
  1. Great communication with team mates and great with sharing to other team members how they can improve on their skils and their assignments 
  
  2. I have built and tested full stack software projects, so I am able to critique potential problems in projects before they might arise  
* **Skill to Improve This Semester:** Wokring with other team mates and learning how to work with a team
* **Preferred Working Style:** Having discussion with team mates, while also sharing code and ideas with others 
 

* **Name:** Hamza Hassan

* **Assigned Role:** Project manager
* **Technical/Professional Strengths:**
  1. Great with leading and organizing team projects. Has a very sharp and straight forward leading approach for the team.  
  2. Has experience with working with teams in other classes and is often a leader in many projects like in software development.

* **Skill to Improve This Semester:** Being able to communicate and understand team building a large project. Also more experience with coding in other languages 
* **Preferred Working Style:** Likes to lead by having meets and check ins with team mates. But also being reached out to by other team mates. 

# 3. "Dream Big" Project Concept

Brainstorm a bold AI-driven technology idea that could address a real community or societal need.

* **Project Name:** Verdant Watch
* **Problem Statement:** 
Wildfires are increasingly detected too late — often by satellite imagery hours after ignition, or by 911 calls once flames are already visible to people. 
In remote/rural areas with sparse population, small fires that could be extinguished in minutes routinely grow into uncontrollable blazes because no one notices until it's too late. 
Existing satellite systems (like NASA FIRMS) have update cycles of 3-12 hours and can't detect fires under a few acres.

* **Target Users:** 
Rural fire departments and forestry agencies (primary responders), utility companies (liable for power-line-sparked fires), insurance companies (risk modeling), and residents in wildfire-prone areas (early evacuation alerts).


* **High-Level Architecture & Tech Stack:** 
Edge sensor nodes: Solar-powered units combining low-res thermal cameras, particulate/smoke sensors, and weather sensors (wind, humidity) deployed on existing infrastructure (cell towers, utility poles) in high-risk zones. 
Onboard inference using a lightweight CNN (e.g., MobileNetV3 or a custom distilled model) running on something like an NVIDIA Jetson Nano or Coral Edge TPU — flags anomalies locally to avoid streaming raw video over limited bandwidth (LoRaWAN or satellite backhaul like Starlink/Swarm).
Fusion layer: A cloud service (could run on AWS IoT + SageMaker) that combines edge alerts with real-time satellite feeds (Sentinel-2, GOES-16), weather station data, and historical fire-spread models to cross-validate and suppress false positives (dust, fog, controlled burns).
Predictive spread model: A physics-informed ML model (trained on historical fire behavior, terrain, and wind data) that forecasts likely spread direction/rate in the first critical hour, feeding directly into dispatch routing.
Alerting: Automated dispatch integration with fire agencies + a public-facing app for hyperlocal resident alerts, geofenced to predicted spread zones.


* **Innovation Factor:** 
Most existing systems are either satellite-only (too slow, low resolution) or human-reported (too slow, unreliable). Verdant Watch's edge-first approach means detection happens in minutes, not hours, and does inference at the sensor rather than requiring constant cloud connectivity — critical in remote areas with poor infrastructure. 
The fusion of ground-truth sensor data with satellite and weather data for spread prediction (not just detection) is the differentiator — it turns the system into a triage/prioritization tool for resource-strapped fire agencies, not just an alarm.

* **Top Technical Risk:** 

False positive management at scale. A thermal/smoke sensor network across thousands of square miles will constantly encounter confounders — sun glare, dust storms, agricultural burns, fog, even steam from industrial sites — that mimic fire signatures. 
Get this wrong and you either desensitize responders (alert fatigue, "crying wolf") or miss real fires by tuning thresholds too conservatively. 
Solving this requires a genuinely hard multi-modal sensor fusion + continual learning problem: the model needs to keep adapting to new environmental noise patterns across wildly different terrains (desert vs. forest vs. grassland) without expensive re-labeling, and do it all under strict edge compute/power constraints since these nodes are solar-powered and often off-grid.

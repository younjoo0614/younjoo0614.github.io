---
layout: cv
title: "Curriculum Vitae"
description: "Education, publications, experience, talks and skills."
permalink: /cv/
---

## Education

- **Sep. 2024 &ndash; Present** &mdash; *Seoul National University (SNU)*, M.S./Ph.D. in Intelligence and Information
	- Advisor: Prof. Jung Ho Ahn (SCALE Lab)
- **Feb. 2022 &ndash; Feb. 2023** &mdash; *ETH Zürich*, Exchange Program
- **Feb. 2019 &ndash; Aug. 2024** &mdash; *Seoul National University (SNU)*, B.S. in Electrical and Computer Engineering

## Selected Research Project

- **DyLLM: Efficient Diffusion LLM Inference via Saliency-based Token Selection and Partial Attention** &mdash; *ICML 2026, First Author*
	- Designed saliency-based token selection and sparse attention to accelerate diffusion LLM inference.
	- Implemented the inference framework in PyTorch/CUDA and released reproducible code.
	- Extended DyLLM to TPU using PyTorch/XLA through the Google TPU Builder Program.

## Publications

<ul>
{% assign pubs = site.publications | sort: 'date' | reverse %}
{% for post in pubs %}
	<li>
		{% assign authors_display = post.authors | default: '' | replace: 'Younjoo Lee', '<strong>Younjoo Lee</strong>' %}
		{% if authors_display != '' %}{{ authors_display }}. {% endif %}<em>{{ post.title }}</em>.{% if post.venue %} {{ post.venue }}{% endif %}{% if post.date %}, {{ post.date | date: "%Y" }}{% endif %}.
		{% if post.paperurl and post.paperurl != '' %}<a href="{{ post.paperurl }}" target="_blank" rel="noopener">[Paper]</a>{% endif %}
		{% if post.codeurl %}<a href="{{ post.codeurl }}" target="_blank" rel="noopener">[Code]</a>{% endif %}
		{% if post.arxivurl %}<a href="{{ post.arxivurl }}" target="_blank" rel="noopener">[arXiv]</a>{% endif %}
		{% if post.excerpt and post.excerpt contains 'Nominated for Best Paper' %}
			<br />- <em>Nominated for Best Paper</em>
		{% endif %}
	</li>
{% endfor %}
</ul>

## Experience

- **Google TPU Builder Program** &mdash; Apr. 2026 &ndash; Present
	- Built an efficient diffusion LLM framework (DyLLM) on TPU using PyTorch/XLA and Pallas kernels in the TPU Sprint.
	<!-- - Attended Google AI DevLabs 2026 (Sunnyvale, California) with DyLLM project. -->
- **MX-LLM Industry&ndash;Academia Research Project**, Samsung Electronics MX &mdash; Apr. 2025 &ndash; Present
	- Conducting research to verify the usability of PIM in Samsung Mobile devices.
- **Visiting Student Researcher**, University of Illinois Urbana-Champaign (UIUC) &mdash; Dec. 2024 &ndash; Feb. 2025
	- Host: Prof. Nam Sung Kim, Department of Electrical and Computer Engineering
- **GPU/HPC Server Administration**, SCALE Lab &mdash; Sep. 2024 &ndash; Present
	- Set up and maintain servers.
	- Plan and configure GPU/HPC server specifications based on workload requirements, including motherboard, PSU, GPU, CPU, memory, storage, and cooling.
	- Troubleshoot server, software, environment, and network issues.
- **[SAFARI](https://safari.ethz.ch) Research Internship**, ETH Zürich &mdash; Sep. 2022 &ndash; Feb. 2023
	- Project: "Comprehensive Characterization and Optimization of Seeding Algorithms on Modern FPGAs"
	- Implemented and accelerated various seeding algorithms on a full read-mapping FPGA/CPU pipeline and evaluated their accuracy and performance on three major read types (ONT, HiFi, and Illumina).
	- Developed HLS kernels and tested them on a real Alveo U55C FPGA provided through the Xilinx HACC program.
	- Teacher, Project & Seminar course at ETH Zürich, Sep. 2022 &ndash; Dec. 2022.
- **LikeLion 8th (2020), Wafflestudio (2021)** &mdash; Web Service Engineering Clubs at SNU
	- Launched a social network web service for tracking users' reading activity on their online bookshelves using Django on AWS Elastic Beanstalk.

## Academic Service

- Reviewer, *IEEE Transactions on Computers (TC)*, 2026
- Artifact Evaluation Reviewer, *HPCA*, 2026

## Skills & Languages

- CUDA/C++, PyTorch/XLA, FPGA HLS, GPU/HPC server maintenance
- Languages: Korean (native), English (fluent)

## Projects

<ul>
{% assign projs = site.projects | sort: 'date' | reverse %}
{% for post in projs %}
	<li>
		{% if post.external_url %}
			<a href="{{ post.external_url }}" target="_blank" rel="noopener">{{ post.title }}</a>
		{% else %}
			<a href="{{ post.url | relative_url }}">{{ post.title }}</a>
		{% endif %}
		{% if post.date %} ({{ post.date | date: "%Y" }}){% endif %}
	</li>
{% endfor %}
</ul>

## Leadership and Awards

- Academic Excellence Scholarship, Seoul National University (2026)
- Champion, Tennis Doubles, Seoul National University Sports Tournament (2023, 2026)
- Cheongpa Scholarship (2025)
- Seoul National University Varsity Tennis Team
- President, SNU Engineering Tennis Club (2020&ndash;2021)
	- Held several tennis tournaments at SNU.

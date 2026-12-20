---
title: Research
others:
  - title: "Opening Pandora's box: Paper mills in conference proceedings"
    authors: A. Abalkina, M. Kunešová, Y. Ozturk, S. Pirelli
    venue: Accountability in Research (Volume 33, 2026)
    slug: pandora
    doi: https://doi.org/10.1080/08989621.2026.2733727
  - title: "Introducing COSIG: The Collection of Open Science Integrity Guides"
    authors: Y. Ozturk, S. Pirelli, R.A.K. Richardson
    venue: PLoS Biology
    slug: cosig
    doi: https://doi.org/10.1371/journal.pbio.3003817
  - title: Lessons Learned from Five Years of Artifact Evaluations at EuroSys
    authors: D. Cono D’Elia, T.D. Doudali, C. Giuffrida, M. Matos, S. Pirelli, G. Portokalidis, V. Schiavoni, S. Signorello, A. Vahldiek-Oberwagner
    venue: REP '25
    slug: eurosys-ae
    doi: https://doi.org/10.1145/3736731.3746152
  - title: Towards Safer Heuristics With XPlain
    venue: HotNets '24
    authors: P. Karimi, S. Pirelli, S. Kakarla, R. Beckett, S. Segarra, B. Li, P. Namyar, B. Arzani
    slug: xplain
    doi: https://doi.org/10.1145/3696348.3696884
  - title: Verifying Software Network Functions with No Verification Expertise
    venue: SOSP '19
    authors: A. Zaostrovnykh, S. Pirelli, R. Iyer, M. Rizzo, L. Pedrosa, K. Argyraki, G. Candea
    slug: vigor
    doi: https://doi.org/10.1145/3341301.3359647
  - title: Performance Contracts for Software Network Functions
    venue: NSDI '19
    authors: R. Iyer, L. Pedrosa, A. Zaostrovnykh, S. Pirelli, K. Argyraki, G. Candea
    slug: bolt
    doi: https://www.usenix.org/conference/nsdi19/presentation/iyer
  - title: A Formally Verified NAT
    venue: SIGCOMM '17
    authors: A. Zaostrovnykh, S. Pirelli, L. Pedrosa, K. Argyraki, G. Candea
    slug: vignat
    doi: https://doi.org/10.1145/3098822.3098833
---

Each project page contains a short blog post summarizing the project's goals, results, and lessons learned.

{% assign sorted_research = site.research | sort_by: "date" | reverse %}
{% for item in sorted_research %}
## [{{ item.title }}](/research/{{ item.slug }})
*{{ item.authors }}*  
{{ item.venue }} {% if item.remarks %}; *{{ item.remarks }}* {% endif %}  
{% if item.doi %} [DOI]({{ item.doi }}) / {% endif %} [Paper]({{ site.baseurl }}/pdf/{{ item.slug }}.pdf) / [Artifact]({{ item.artifact }}) {% if item.video %} / [Video]({{ item.video }}) {% endif %} / [Slides]({{ site.baseurl }}/slides/{{ item.slug }}.pptx)
{% endfor %}


# Projects I've collaborated in

These are projects I was involved in but did not lead.  

{% for item in page.others %}
## {{ item.title }}
*{{ item.authors }}*  
{{ item.venue }}  
[DOI]({{ item.doi }}) / [Paper]({{ site.baseurl }}/pdf/{{ item.slug }}.pdf)
{% endfor %}

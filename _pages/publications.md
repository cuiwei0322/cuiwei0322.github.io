---
layout: page
permalink: /publications/
title: 期刊论文
description: 仅列出崔巍担任第一作者或通讯作者（含共同通讯）的已发表期刊论文，按年份倒序排列。
years: [2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019, 2018, 2017, 2016, 2015]
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography --query @article[cui_role] %}

</div>

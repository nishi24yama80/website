---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
author: research
hide_title: true
---

{% include base_path %}

Working papers
======

**Bidding Away the Incentives to Drill: Revenue-Sharing Auctions in Mexico's Oil Industry**<br>
<a href="#abstract-oil-auctions" class="abstract-toggle" aria-expanded="false" aria-controls="abstract-oil-auctions">[Abstract]</a> [[Draft]]({{ base_path }}/files/draft_revenue_sharing_auctions.pdf) [[Slides]]({{ base_path }}/files/slides_revenue_sharing_auctions.pdf)

<div id="abstract-oil-auctions" class="paper-abstract" hidden markdown="1">
Many governments allocate oil fields and mines through revenue-sharing auctions, which award the resource to the firm that bids the highest share of its future revenue. Because the winning bid acts as a tax on the winner's later revenue, rules that raise it, such as a higher minimum bid, can discourage the drilling on which the government's revenue depends. Using the bids and subsequent drilling of the 104 blocks that Mexico awarded in its 2015–2018 oil auctions, and instrumenting the winning bid with the competitiveness of the other blocks in the same tender to address its endogeneity, I find that a 10-percentage-point higher bid lowers the hazard of starting to drill by 30 percent and delays the start of drilling. A model of bidding and the timing of drilling separates this incentive effect from the selection of lower-cost winners. Raising the minimum bid above about 20 percent lowers the government's revenue because the incentive effect dominates. Bonus and profit-sharing auctions avoid the distortion but are hard to implement where insurance markets are thin and costs are hard to monitor. When the outcome of an auction shapes the winner's later decisions, the government should design the auction with the winner's incentives in mind.
</div>

**Production Function Estimation with a Fixed Point Approach**<br>
<a href="#abstract-prod-func" class="abstract-toggle" aria-expanded="false" aria-controls="abstract-prod-func">[Abstract]</a> [[Draft]]({{ base_path }}/files/draft_production_function_estimation.pdf)

<div id="abstract-prod-func" class="paper-abstract" hidden markdown="1">
Trunschke and Judd (2024) estimate production functions from the first-order conditions for inputs, an approach that is especially useful when firm-level input prices or expenditure shares are observed. They implement the estimator by constrained GMM, which is computationally demanding because the moment conditions are nonlinear in a high-dimensional parameter space. We show that, with a Cobb–Douglas production function, the Trunschke–Judd (TJ) estimator can be recast as a fixed-point problem in which each iteration consists of one OLS regression and one just-identified IV regression. The same characterization extends to the translog production function, where the material coefficients are solved once from a small nonlinear system before the iteration starts. In simulations, the fixed-point estimator reaches the same estimates as GMM whenever both find a solution, in about 2% of the computation time, and it signals when the moment conditions have no solution in the parameter space. We also apply the estimator to the Chilean manufacturing data used by Trunschke and Judd (2024).
</div>

Work in progress
======

**The Price of Punctuality: Performance-Based Screening in Philippine Public Works**, with [Ze Wang](https://zewangemily.github.io/)<br>
<a href="#abstract-procurement" class="abstract-toggle" aria-expanded="false" aria-controls="abstract-procurement">[Abstract]</a>

<div id="abstract-procurement" class="paper-abstract" hidden markdown="1">
Public works in developing countries are often late. Instead of barring contractors behind schedule from procurement auctions, a milder rule lets them bid but threatens to reject a delayed winner after the auction, so firms self-select into bidding. Using Philippine road construction auctions, we ask whether a higher risk of ex post disqualification discourages delayed contractors from bidding, and how much it raises the price by weakening competition. A regression discontinuity design at the delay threshold shows that delayed contractors bid less, mostly those that rarely won before. In a structural model of entry and bidding, the delayed firms that stay out have high costs and would rarely have won, so self-selection does little for timeliness. The gain comes from rejecting delayed winners. Moving from no screening to a complete ban cuts late delivery by about a quarter but raises the price, mainly because contracts shift to higher-cost firms.
</div>

**Staying for Opportunity: Evidence from an In-Situ Housing Lottery in a Low-Income Community**, with [Andrew S. Griffen](https://andrew-griffen.github.io/), [Yukichi Mano](https://hri.ad.hit-u.ac.jp/html/100000119_profile_en.html), [Yasuyuki Sawada](https://sites.google.com/site/yasuyukisawadapage/main), and [Ze Wang](https://zewangemily.github.io/)<br>
<a href="#abstract-housing" class="abstract-toggle" aria-expanded="false" aria-controls="abstract-housing">[Abstract]</a>

<div id="abstract-housing" class="paper-abstract" hidden markdown="1">
Improving housing can change more than living conditions: it can reshape household production, labor supply, and schooling. We study a lottery for new public housing built on the site of homes destroyed by a major fire in a low-income community in Manila. Because winners and losers remained in the same community, the lottery identifies the effects of being offered upgraded housing without the neighborhood changes associated with relocation. Winning the lottery increased access to piped water and electricity by 65 and 27 percentage points, respectively, and increased ownership of utility-dependent appliances not provided by the program. Water collection declined, indoor environmental conditions improved, and serious psychological distress fell. Among adults employed at endline, winners worked longer hours, while youth employment declined and school enrollment increased by 15 percentage points. Youth were also more likely to study at home. Beneficiaries faced higher housing payments, however. Model-based counterfactuals suggest that improved infrastructure encouraged appliance adoption and reduced home-production time, whereas higher rent accounted for most of the increase in adult market work. Under baseline valuation assumptions, a component-based welfare calculation yields an estimated marginal value of public funds (MVPF) of 1.10. These findings highlight how housing upgrading can reshape household economic decisions through both improved infrastructure and recurring payment obligations.
</div>

<style>
  .paper-abstract { margin: 0.4em 0 1.2em 1.2em; font-size: 0.9em; line-height: 1.5; }
  .abstract-toggle { cursor: pointer; }
</style>

<script>
  document.querySelectorAll('.abstract-toggle').forEach(function (link) {
    link.addEventListener('click', function (event) {
      event.preventDefault();
      var box = document.getElementById(link.getAttribute('aria-controls'));
      box.hidden = !box.hidden;
      link.setAttribute('aria-expanded', String(!box.hidden));
    });
  });
</script>

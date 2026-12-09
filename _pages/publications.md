---
title: "Publications"
permalink: /publications/
author_profile: true
---

Published works and works accepted for publication. Within each category, accepted works come first, then published works in reverse chronological order. Selected publications are marked with ★; English translations of non-English titles are given in grey. See also my [ORCID profile](https://orcid.org/0000-0002-1141-7640) and [Google Scholar](https://scholar.google.com/citations?user=6x2Y7PkAAAAJ).

<div class="pub-filter" role="group" aria-label="Filter publications by research line">
  <span class="pub-filter__label">Research line:</span>
  <button type="button" class="pub-filter__btn is-active" data-filter="all">All</button>
  <button type="button" class="pub-filter__btn" data-filter="vivo">ViVo</button>
  <button type="button" class="pub-filter__btn" data-filter="panics">Media panics</button>
  <button type="button" class="pub-filter__btn" data-filter="digital">Digital comics</button>
  <button type="button" class="pub-filter__btn" data-filter="sport">Sport</button>
  <button type="button" class="pub-filter__btn" data-filter="messina">Digital refunctionalisation</button>
  <button type="button" class="pub-filter__btn" data-filter="selected">★ Selected</button>
</div>

## Monograph

{% include pub-list.html type="monograph" %}

**In peer review:** *Panics in Comics: Moral Regulation, Media Change, and Cultural Conflict in Italy (1950s–Present)*. Leuven University Press, series *Studies in European Comics and Graphic Novels*.

## Peer-reviewed journal articles

{% include pub-list.html type="article" %}

## Peer-reviewed book chapters

{% include pub-list.html type="chapter" %}

## Conference proceedings

{% include pub-list.html type="proceedings" %}

## Edited volumes and journal special issues

{% include pub-list.html type="edited" %}

## Reviews, introductions and prefaces

{% include pub-list.html type="review" %}

## Other publications

{% include pub-list.html type="other" %}

## Research data

{% include pub-list.html type="data" %}

<script>
document.addEventListener('DOMContentLoaded', function () {
  var btns = document.querySelectorAll('.pub-filter__btn');
  btns.forEach(function (b) {
    b.addEventListener('click', function () {
      btns.forEach(function (x) { x.classList.remove('is-active'); x.setAttribute('aria-pressed', 'false'); });
      b.classList.add('is-active'); b.setAttribute('aria-pressed', 'true');
      var f = b.dataset.filter;
      document.querySelectorAll('li.pub').forEach(function (li) {
        var show = f === 'all' || (f === 'selected' ? li.querySelector('.pub__star') : (' ' + li.dataset.tags + ' ').indexOf(' ' + f + ' ') > -1);
        li.hidden = !show;
      });
      document.querySelectorAll('.pub-list').forEach(function (ul) {
        var any = Array.prototype.some.call(ul.children, function (li) { return !li.hidden; });
        var h = ul.previousElementSibling; while (h && !/^H2$/.test(h.tagName)) { h = h.previousElementSibling; }
        ul.hidden = !any; if (h) { h.hidden = !any; }
      });
    });
  });
});
</script>

---
layout: page
title: Presentation
permalink: /presentation/
description: "The Digital Fruit Fly Brain — presentation slides (PDF)."
---

{%- comment -%}
  The PDF file name contains spaces and capital letters, so the path is
  URL-encoded (%20) and must match the file name exactly (case-sensitive).
  relative_url keeps the link correct for any site.baseurl.
{%- endcomment -%}
{%- assign pdf_url = "/pdf/The%20Digital%20Fruit%20Fly%20Brain.pdf" | relative_url -%}

## Digital Fruit Fly Brain

Welcome to my presentation on **The Digital Fruit Fly Brain**. You can read the slides right here on the page, open them in a new tab, or download the PDF.
{: .page-lead}

[Open PDF in new tab]({{ pdf_url }}){: .btn .btn-primary target="_blank" rel="noopener"}
[Download PDF]({{ pdf_url }}){: .btn .btn-secondary download=""}
{: .button-row}

<div class="pdf-frame">
  <object data="{{ pdf_url }}" type="application/pdf" width="100%" height="100%" aria-label="The Digital Fruit Fly Brain presentation (PDF)">
    <p class="pdf-fallback">Your browser can't display the PDF here. <a href="{{ pdf_url }}" target="_blank" rel="noopener">Open the presentation (PDF)</a> instead.</p>
  </object>
</div>

[← Back to Home]({{ '/' | relative_url }})
{: .back-link}

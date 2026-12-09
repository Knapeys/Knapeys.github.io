---
layout: page
title: Presentation
permalink: /presentation/
---

{%- comment -%}
  The file name has spaces and capital letters, so the path is URL-encoded
  (%20) and matches "pdf/The Digital Fruit Fly Brain.pdf" exactly.
  relative_url keeps it correct for any site.baseurl.
{%- endcomment -%}
{%- assign pdf_url = '/pdf/The%20Digital%20Fruit%20Fly%20Brain.pdf' | relative_url -%}

# Digital Fruit Fly Brain
{: .page-title}

Welcome to my presentation.
{: .page-lead}

[Open PDF]({{ pdf_url }}){: .btn .btn-primary .btn-pdf target="_blank" rel="noopener"}
{: .btn-row}

<div class="pdf-viewer">
  <div class="pdf-viewer-bar" aria-hidden="true">
    <span class="pdf-dots"><i></i><i></i><i></i></span>
    <span class="pdf-file">The Digital Fruit Fly Brain.pdf</span>
  </div>
  <object data="{{ pdf_url }}" type="application/pdf" width="100%" height="800px">
    <p>Tarayıcınız PDF görüntülemeyi desteklemiyor. Sunumu indirmek için <a href="{{ pdf_url }}" download>buraya tıklayın</a>.</p>
  </object>
</div>

<div class="page-actions" markdown="1">

[Download PDF]({{ pdf_url }}){: .btn .btn-ghost .btn-download download=""}

[← Back to Home]({{ '/' | relative_url }}){: .link-back}

</div>

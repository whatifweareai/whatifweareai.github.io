---
layout: default
book: the-hum
---
{%- assign hum = site.data.books | where: "id", "the-hum" | first -%}
{%- assign dropout = site.data.books | where: "id", "dropout" | first -%}
<section class="hero">
  <div class="hero-text">
    <h1>{{ site.title }}</h1>
    <p class="subtitle">{{ site.subtitle }}</p>
    <p class="tagline"><em>{{ site.tagline }}</em></p>
    <p class="byline">by {{ site.author }}</p>
    {% include buy.html book=hum %}
    <p class="inside-link"><a href="{{ '/inside/' | relative_url }}">See the contents and read six passages</a></p>
  </div>
  <div class="book-col">
  <div class="book">
    <span class="hum" aria-hidden="true"></span>
    <picture>
      <source srcset="{{ hum.cover_webp | relative_url }}" type="image/webp">
      <img src="{{ hum.cover | relative_url }}" width="562" height="900" fetchpriority="high" alt="Cover of {{ site.title }}: {{ site.subtitle }}">
    </picture>
  </div>
  {% include sidebar.html %}
  </div>
</section>

When I was a boy, a computer read eight digits of my birth data and made two predictions about my life. Both came true.

That evening has bothered me ever since. If a machine can call a life in advance, then a life is the kind of thing that can be called in advance, and that is a far stranger fact than any horoscope.

*The Hum* is a memoir and an argument. Years later, while training convolutional neural networks, I began to notice that the words of training (weights, gradients, dropout, a run with a purpose) described my own life uncomfortably well. So the book asks: what if we are not the programmers but the model?

It does not ask you to believe. The first page says it is a work of fiction, until science proves it to be the truth.

Read it as an argument you are free to lose. Read it as the story of a mother who came home happy. Either way, the destination is not proof. It is peace.

<section class="also" aria-labelledby="dropout-heading">
<a class="also-cover" href="{{ dropout.url | relative_url }}" tabindex="-1" aria-hidden="true">
<picture>
<source srcset="{{ dropout.cover_webp | relative_url }}" type="image/webp">
<img src="{{ dropout.cover | relative_url }}" width="562" height="900" loading="lazy" decoding="async" alt="">
</picture>
</a>
<div class="also-text">
<p class="also-kicker">The second book</p>
<h2 id="dropout-heading"><a href="{{ dropout.url | relative_url }}">{{ dropout.title }}</a></h2>
<p class="also-sub">{{ dropout.subtitle }}</p>
<p><em>DROPOUT</em> is a spin-off of <em>The Hum: What If? We Are AI</em>. <em>The Hum</em> makes the case that we might be a model in training. <em>DROPOUT</em> tells the same idea as a story, a locked-room murder mystery, for readers who would rather follow a case than an argument.</p>
{% include buy.html book=dropout %}
<p class="inside-link"><a href="{{ dropout.url | relative_url }}">More about DROPOUT</a></p>
</div>
</section>

<section class="subscribe" aria-labelledby="subscribe-heading">
<h2 id="subscribe-heading">Notes from the author</h2>
<p>Occasional updates about the book. No spam, and you can unsubscribe at any time.</p>
<form action="https://buttondown.com/api/emails/embed-subscribe/whatifweareai" method="post" target="_blank">
<label for="subscribe-email">Your email address</label>
<div class="subscribe-row">
<input type="email" name="email" id="subscribe-email" required autocomplete="email">
<input type="submit" value="Subscribe">
</div>
</form>
<p class="credit"><a href="https://buttondown.com/refer/whatifweareai">Powered by Buttondown</a></p>
</section>

*For Amma, who came home happy, and Achan who walked with me.*

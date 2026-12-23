---
layout: home
description: The open community around the Atlas of Living Australia platform. National and thematic biodiversity data portals built with the ALA open source software.
---
{%- include la-stats.html -%}

<section class="hero" style="background-image: url({{ '/assets/img/participants/au-5.jpg' | relative_url }});">
  <div class="container">
    <div class="hero-content">
      <div class="eyebrow">Living Atlases Community · since 2013</div>
      <h1 class="text-balance">The open community around the <em>Atlas of Living Australia</em> platform</h1>
      <p class="hero-lead">As GBIF nodes, one of our goals is to highlight our publishers and their data. To achieve this, the Atlas of Living Australia (ALA) developed <a href="https://github.com/AtlasOfLivingAustralia/" target="_blank" rel="noopener noreferrer">a huge open source platform</a> with several modules re-usable by other organizations.</p>
      <div class="hero-actions">
        <a href="{{ '/participants' | relative_url }}" class="btn btn-lg btn-leaf">Explore the portals <i class="mdi mdi-arrow-right" aria-hidden="true"></i></a>
        <a href="{{ '/quick-start' | relative_url }}" class="btn btn-lg btn-ghost">Deploy your own portal</a>
      </div>
    </div>
  </div>
  <a class="photo-credit" href="https://images.ala.org.au/image/179b8bf5-6858-4798-8ab0-c6ef00e7393b" target="_blank" rel="noopener noreferrer"><em>Myrmecobius fasciatus</em> Waterhouse, 1836 · © Owen Lishmund, CC-BY-3.0</a>
</section>

<section class="stats">
  <div class="container">
    <div class="stats-card">
      <div class="stat"><div class="stat-value">{{ la_live_portals }}</div><div class="stat-label">live data portals</div></div>
      <div class="stat"><div class="stat-value">{{ la_countries }}</div><div class="stat-label">countries involved</div></div>
      <div class="stat"><div class="stat-value">{{ site.events.size }}</div><div class="stat-label">workshops &amp; events</div></div>
      <div class="stat"><div class="stat-value">100%</div><div class="stat-label">open source</div></div>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="section-head">
      <div class="eyebrow">Get involved</div>
      <h2>Built together, reused everywhere</h2>
      <p>Since 2013, the community around this tool has organized technical workshops to present ALA modules to other institutions that wanted to implement it, to improve already existing national data portals and to learn from each other’s achievements.</p>
    </div>
    <div class="row">
      <div class="col-md-4 mb-4 mb-md-0">
        <a class="feature-card" href="{{ '/participants' | relative_url }}">
          <span class="feature-icon"><i class="mdi mdi-earth" aria-hidden="true"></i></span>
          <h3>Participants</h3>
          <p>We are a worldwide community of Living Atlases biodiversity portals.</p>
          <span class="feature-link">Browse portals <i class="mdi mdi-arrow-right" aria-hidden="true"></i></span>
        </a>
      </div>
      <div class="col-md-4 mb-4 mb-md-0">
        <a class="feature-card is-amber" href="{{ '/about/lamc' | relative_url }}">
          <span class="feature-icon"><i class="mdi mdi-account-group-outline" aria-hidden="true"></i></span>
          <h3>Management Committee</h3>
          <p>The LAMC is responsible for the global management of the LA community.</p>
          <span class="feature-link">Meet the LAMC <i class="mdi mdi-arrow-right" aria-hidden="true"></i></span>
        </a>
      </div>
      <div class="col-md-4">
        <a class="feature-card is-dark" href="{{ '/quick-start' | relative_url }}">
          <span class="feature-icon"><i class="mdi mdi-code-tags" aria-hidden="true"></i></span>
          <h3>For technical people</h3>
          <p>Evaluate, install and maintain a LA portal in a couple of hours with the LA Toolkit.</p>
          <span class="feature-link">Quick start <i class="mdi mdi-arrow-right" aria-hidden="true"></i></span>
        </a>
      </div>
    </div>
  </div>
</section>

<section class="section pt-0">
  <div class="container">
    <div class="section-head-row">
      <div class="section-head">
        <div class="eyebrow">Featured portals</div>
        <h2>Portals powered by Living Atlases</h2>
      </div>
      <a class="link-arrow" href="{{ '/participants' | relative_url }}">All participants <i class="mdi mdi-arrow-right" aria-hidden="true"></i></a>
    </div>
    {%- include carousel.html -%}
  </div>
</section>

<section class="section section-mint">
  <div class="container">
    <div class="row align-items-center">
      <div class="col-lg-4 mb-4 mb-lg-0">
        <div class="eyebrow">A worldwide community</div>
        <h2 class="map-title text-balance">From Croatia to Tanzania, from Guatemala to Australia</h2>
        <p>National and thematic portals in {{ la_countries }} countries use or are evaluating the Living Atlases platform. This map is drawn from our participants list, so it updates itself whenever a portal goes live.</p>
        <a class="btn btn-primary mt-2" href="{{ '/participants' | relative_url }}">See all participants</a>
      </div>
      <div class="col-lg-8">
        <div class="map-card">
          {%- include world-map.html -%}
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="section-head-row">
      <div class="section-head">
        <div class="eyebrow">Latest news</div>
        <h2>What’s happening</h2>
      </div>
      <a class="link-arrow" href="{{ '/news' | relative_url }}">All news <i class="mdi mdi-arrow-right" aria-hidden="true"></i></a>
    </div>
    <div class="row">
      {%- for post in site.posts limit: 3 %}
      <div class="col-md-4 mb-4">
        {%- include news-card.html post=post -%}
      </div>
      {%- endfor %}
    </div>
  </div>
</section>

<section class="cta-band" style="background-image: url({{ '/assets/img/participants/au-7.jpg' | relative_url }});">
  <div class="container">
    <div class="row align-items-center">
      <div class="col-lg-6 mb-4 mb-lg-0">
        <div class="eyebrow">Join the community</div>
        <h2>Developers who love working together</h2>
        <p>We are a group of developers that love to work together and improve tools to facilitate a free and open access to biodiversity data.</p>
      </div>
      <div class="col-lg-6">
        <div class="channel-list">
          <a class="channel" href="https://atlaslivingaustralia.slack.com" target="_blank" rel="noopener noreferrer">
            <span class="channel-icon"><i class="mdi mdi-slack" aria-hidden="true"></i></span>
            <span><strong>Slack · #gbif-node-developers</strong><small>Our main meeting point</small></span>
            <i class="mdi mdi-arrow-right channel-arrow" aria-hidden="true"></i>
          </a>
          <a class="channel" href="https://lists.gbif.org/mailman/listinfo/ala-portal" target="_blank" rel="noopener noreferrer">
            <span class="channel-icon"><i class="mdi mdi-email-outline" aria-hidden="true"></i></span>
            <span><strong>Mailing list · ala-portal</strong><small>Workshops, project calls and news</small></span>
            <i class="mdi mdi-arrow-right channel-arrow" aria-hidden="true"></i>
          </a>
          <a class="channel" href="https://bsky.app/profile/living-atlases.gbif.org" target="_blank" rel="noopener noreferrer">
            <span class="channel-icon"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" aria-hidden="true"><path d="M111.8 62.2C170.2 105.9 233 194.7 256 242.4c23-47.6 85.8-136.4 144.2-180.2c42.1-31.6 110.3-56 110.3 21.8c0 15.5-8.9 130.5-14.1 149.2C478.2 298 412 314.6 353.1 304.5c102.9 17.5 129.1 75.5 72.5 133.5c-107.4 110.2-154.3-27.6-166.3-62.9l0 0c-1.7-4.9-2.6-7.8-3.3-7.8s-1.6 3-3.3 7.8l0 0c-12 35.3-59 173.1-166.3 62.9c-56.5-58-30.4-116 72.5-133.5C100 314.6 33.8 298 15.7 233.1C10.4 214.4 1.5 99.4 1.5 83.9c0-77.8 68.2-53.4 110.3-21.8z"/></svg></span>
            <span><strong>Bluesky · @living-atlases.gbif.org</strong><small>Follow us, or DM us for a Slack invitation</small></span>
            <i class="mdi mdi-arrow-right channel-arrow" aria-hidden="true"></i>
          </a>
        </div>
      </div>
    </div>
  </div>
  <span class="photo-credit"><em>Catostylus mosaicus</em> · © Matty Testoni, CC-BY-NC-4.0</span>
</section>

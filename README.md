# Free Shopify "Become a Seller" Page & Homepage CTA Banner (With Google Sheets + Email Sync)

Turn any Shopify store into a multi-vendor or partner-ready marketplace without paying monthly subscription fees for form-builder apps. This self-contained setup gives you a high-converting **Become a Seller** landing page, a popup application modal, and a matching **Homepage CTA Banner**—all powered by native Shopify Liquid and synced directly to **Google Sheets** and your store's **Email Inbox**.

---

## Why Use This Setup?

* **$0 Recurring App Fees:** Replaces paid form builders and lead-capture apps with native Shopify Liquid and free Google Forms/Sheets integration.
* **Dual-Channel Lead Capture:** Every application automatically triggers a standard Shopify email notification to your team *and* logs a structured row in Google Sheets for tracking and onboarding.
* **Fail-Safe Submission:** Uses an asynchronous background request with an 800ms safety timeout—even if Google Forms is slow or blocked on a user's network, the Shopify email submission still completes.
* **Zero External Dependencies:** All HTML, responsive CSS, and JavaScript are self-contained inside two Liquid files—no extra CSS/JS asset files required.
* **Theme Editor Configurable:** Store name (`{{ shop.name }}`), banner copy, links, and Google Form IDs are editable directly from the Shopify Theme Customizer without touching code.

---

## Step 1: Set Up Google Forms & Extract Your Field IDs

Before adding the code to Shopify, create the Google Form that will act as the bridge into your Google Sheet.

1. Go to [Google Forms](https://forms.google.com) and create a **Blank Form** titled *Seller Applications*.
2. Add **6 Short Answer** questions (keep all fields *not required* in Google Forms so your Shopify form handles validation cleanly):
* `Full Name`
* `Mobile Number`
* `Email Address`
* `Business / Store Name`
* `Primary Category`
* `Tax ID / Business Reg. No.`


3. Click the **Responses** tab → click **Link to Sheets** → create a new spreadsheet. All future seller applications will appear here automatically.
4. **Get your Form URL & Entry IDs (Fastest Method):**
* Click the **three-dot menu (⋮)** in the top right of Google Forms → select **Get pre-filled link**.
* Type dummy values into each field (e.g., `NAME`, `PHONE`, `EMAIL`, `BIZ`, `CAT`, `TAX`) and click **Get link** → **Copy link**.
* Paste the link into a text editor. It will look like this:
`[https://docs.google.com/forms/d/e/1FAIpQLSe.../viewform?usp=pp_url&entry.111111=NAME&entry.222222=PHONE](https://docs.google.com/forms/d/e/1FAIpQLSe.../viewform?usp=pp_url&entry.111111=NAME&entry.222222=PHONE)...`
* **Action URL:** Copy everything up to `/viewform` and replace `/viewform` with `/formResponse`.
* **Entry IDs:** Note down each `entry.XXXXXXX` corresponding to your 6 fields.



---

## Step 2: Add the "Become a Seller" Landing Page Section

1. In your Shopify Admin, go to **Online Store → Themes → ... → Edit code**.
2. Open the **Sections** folder and click **Add a new section**.
3. Name it `become-a-seller.liquid` and paste the complete, self-contained code below:

```liquid
{% comment %}
  Generic "Become a Seller" Landing Page Section
  - Dual-submits to Shopify Contact Form (Email) + Google Forms (Google Sheets)
  - 100% self-contained HTML, CSS, JS, and Theme Editor settings
{% endcomment %}

<!-- ================= HERO SECTION ================= -->
<section class="sp-seller-hero">
  <div class="sp-container">
    <div class="sp-left">
      <span class="sp-badge">
        <span class="sp-pulse-dot"></span> {{ section.settings.hero_badge }}
      </span>

      <h1>
        Become a Seller on <br />
        <span class="sp-gradient-text">{{ shop.name }}</span>
      </h1>

      <p>{{ section.settings.hero_subtitle }}</p>

      <div class="sp-buttons">
        <a href="#seller-form" class="sp-btn-primary">
          Start Selling Now <span>&rarr;</span>
        </a>
        <a href="#sp-benefits" class="sp-btn-outline">
          Explore Benefits
        </a>
      </div>

      <div class="sp-features">
        <div class="sp-feature-item"><span class="sp-check-icon">✓</span> Zero Registration Fee</div>
        <div class="sp-feature-item"><span class="sp-check-icon">✓</span> Nationwide Logistics</div>
        <div class="sp-feature-item"><span class="sp-check-icon">✓</span> Timely Payouts</div>
        <div class="sp-feature-item"><span class="sp-check-icon">✓</span> Growth Analytics</div>
      </div>
    </div>

    <div class="sp-right">
      <div class="sp-image-wrapper">
        {% if section.settings.hero_image != blank %}
          <img
            src="{{ section.settings.hero_image | image_url: width: 900 }}"
            alt="Sell on {{ shop.name }}"
            width="900"
            height="600"
            loading="lazy"
          >
        {% else %}
          <img
            src="https://images.unsplash.com/photo-1521791136064-7986c2920216?w=900"
            alt="Sell on {{ shop.name }}"
            width="900"
            height="600"
            loading="lazy"
          >
        {% endif %}

        <div class="sp-floating-card one">
          <span class="sp-icon">📦</span>
          <div>
            <strong>Order Surge</strong>
            <small>Daily Volume Rising</small>
          </div>
        </div>

        <div class="sp-floating-card two">
          <span class="sp-icon">📈</span>
          <div>
            <strong>3x Growth</strong>
            <small>Avg. Seller Revenue</small>
          </div>
        </div>

        <div class="sp-floating-card three">
          <span class="sp-icon">⭐</span>
          <div>
            <strong>100%</strong>
            <small>Seller-First Platform</small>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= WHY CHOOSE US ================= -->
<section class="sp-why-sell" id="sp-benefits">
  <div class="sp-container-single">
    <div class="sp-section-heading">
      <span class="sp-section-badge">WHY CHOOSE {{ shop.name | upcase }}</span>
      <h2>Everything You Need to <span>Scale Your Brand</span></h2>
      <p>Powerful technology, reliable fulfillment support, and data-driven tools designed to grow your business.</p>
    </div>

    <div class="sp-benefit-grid">
      <div class="sp-benefit-card">
        <div class="sp-icon-circle">📦</div>
        <h3>Rapid Listing</h3>
        <p>List single items or bulk catalogs in minutes using our streamlined seller workflow.</p>
      </div>

      <div class="sp-benefit-card">
        <div class="sp-icon-circle">💳</div>
        <h3>Automated Payouts</h3>
        <p>Enjoy transparent, timely payment settlements directly into your registered bank account.</p>
      </div>

      <div class="sp-benefit-card">
        <div class="sp-icon-circle">🚚</div>
        <h3>Wide Customer Reach</h3>
        <p>Tap into active shoppers nationwide with integrated shipping and fulfillment partners.</p>
      </div>

      <div class="sp-benefit-card">
        <div class="sp-icon-circle">📊</div>
        <h3>Smart Analytics</h3>
        <p>Track demand trends, inventory levels, and customer insights to optimize your catalog.</p>
      </div>

      <div class="sp-benefit-card">
        <div class="sp-icon-circle">🛡️</div>
        <h3>Seller Protection</h3>
        <p>Benefit from transparent return policies, fraud checks, and secure transactions.</p>
      </div>

      <div class="sp-benefit-card">
        <div class="sp-icon-circle">🤝</div>
        <h3>Dedicated Support</h3>
        <p>Get personalized guidance from our onboarding specialists to optimize listings and boost sales.</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= SELLER CONTROL ================= -->
<section class="sp-control-section">
  <div class="sp-container">
    <div class="sp-benefits-left">
      <span class="sp-section-badge">COMPLETE CONTROL</span>
      <h2>Build Your Brand with <span>Total Flexibility</span></h2>
      <p>
        Take full command of your product catalog, pricing strategies, inventory levels, and promotional campaigns from one central place.
      </p>
      <a href="#seller-form" class="sp-btn-primary">Get Started Today &rarr;</a>
    </div>

    <div class="sp-benefits-right">
      <div class="sp-benefit-boxes-stacked">
        <div class="sp-benefit-item">
          <div class="sp-benefit-icon">🏷️</div>
          <div class="sp-benefit-content">
            <h3>Flexible Pricing</h3>
            <p>Run targeted discounts, seasonal sales, or custom promotional bundles.</p>
          </div>
        </div>

        <div class="sp-benefit-item">
          <div class="sp-benefit-icon">⚙️</div>
          <div class="sp-benefit-content">
            <h3>Stock Sync</h3>
            <p>Seamlessly update inventory and prices across categories with zero downtime.</p>
          </div>
        </div>

        <div class="sp-benefit-item">
          <div class="sp-benefit-icon">🔄</div>
          <div class="sp-benefit-content">
            <h3>Seamless Returns</h3>
            <p>Hassle-free return tracking and clear inventory reconciliation.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= HOW IT WORKS ================= -->
<section class="sp-process">
  <div class="sp-container-single">
    <div class="sp-section-heading">
      <span class="sp-section-badge">ONBOARDING JOURNEY</span>
      <h2>Start Selling in <span>5 Simple Steps</span></h2>
      <p>Our fast-track onboarding process gets your products in front of buyers quickly.</p>
    </div>

    <div class="sp-timeline">
      <div class="sp-timeline-step">
        <div class="sp-step-num">01</div>
        <div class="sp-timeline-card">
          <div class="sp-timeline-icon">📝</div>
          <h3>Apply Online</h3>
          <p>Submit your contact and business details via our quick application form.</p>
        </div>
      </div>

      <div class="sp-timeline-step">
        <div class="sp-step-num">02</div>
        <div class="sp-timeline-card">
          <div class="sp-timeline-icon">📄</div>
          <h3>Submit Documents</h3>
          <p>Share your business registration, tax ID, and bank payout information.</p>
        </div>
      </div>

      <div class="sp-timeline-step">
        <div class="sp-step-num">03</div>
        <div class="sp-timeline-card">
          <div class="sp-timeline-icon">⚡</div>
          <h3>Fast Verification</h3>
          <p>Our onboarding team reviews and approves your seller profile.</p>
        </div>
      </div>

      <div class="sp-timeline-step">
        <div class="sp-step-num">04</div>
        <div class="sp-timeline-card">
          <div class="sp-timeline-icon">📦</div>
          <h3>List Products</h3>
          <p>Upload product images, descriptions, pricing, and stock counts.</p>
        </div>
      </div>

      <div class="sp-timeline-step">
        <div class="sp-step-num">05</div>
        <div class="sp-timeline-card">
          <div class="sp-timeline-icon">🚀</div>
          <h3>Receive Orders</h3>
          <p>Start fulfilling orders and scaling your brand across our marketplace.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= SELLER FORM POPUP MODAL ================= -->
<div id="sp-seller-modal" class="sp-modal-overlay" aria-hidden="true" role="dialog" aria-labelledby="sp-modal-title">
  <div class="sp-modal-container">
    <button type="button" class="sp-modal-close" id="sp-close-modal" aria-label="Close modal">&times;</button>

    <div class="sp-modal-header" id="sp-modal-header">
      <span class="sp-badge">
        <span class="sp-pulse-dot"></span> Partner With Us
      </span>
      <h2 id="sp-modal-title">Start Selling on <span>{{ shop.name }}</span></h2>
      <p>Fill out the details below and our seller team will contact you within 3 to 5 working days.</p>
    </div>

    {% form 'contact', id: 'sp-seller-form', class: 'sp-seller-form' %}

      {% if form.posted_successfully? %}
        <script>
          document.addEventListener('DOMContentLoaded', function() {
            var modal = document.getElementById('sp-seller-modal');
            var sellerForm = document.getElementById('sp-seller-form');
            var successMessage = document.getElementById('sp-success-message');
            var modalHeader = document.getElementById('sp-modal-header');

            if (modal && sellerForm && successMessage) {
              sellerForm.style.display = 'none';
              if (modalHeader) modalHeader.style.display = 'none';
              successMessage.style.display = 'block';
              modal.classList.add('is-active');
              modal.setAttribute('aria-hidden', 'false');
              document.body.style.overflow = 'hidden';
            }
          });
        </script>
      {% endif %}

      {% if form.errors %}
        <div class="sp-form-error">
          {{ form.errors | default_errors }}
        </div>
      {% endif %}

      <input type="hidden" name="contact[Subject]" value="New Seller Registration - {{ shop.name }}" />

      <div class="sp-form-grid">
        <div class="sp-form-group">
          <label for="sp-seller-name">Full Name <span>*</span></label>
          <input type="text" id="sp-seller-name" name="contact[Full Name]" placeholder="e.g. Alex Morgan" required autocomplete="name" />
        </div>

        <div class="sp-form-group">
          <label for="sp-seller-phone">Phone / Mobile Number <span>*</span></label>
          <input type="tel" id="sp-seller-phone" name="contact[Phone]" placeholder="e.g. +1 555 019 2834" required autocomplete="tel" />
        </div>

        <div class="sp-form-group full-width">
          <label for="sp-seller-email">Email Address <span>*</span></label>
          <input type="email" id="sp-seller-email" name="contact[email]" placeholder="you@business.com" required autocomplete="email" />
        </div>

        <div class="sp-form-group">
          <label for="sp-seller-business">Business / Store Name <span>*</span></label>
          <input type="text" id="sp-seller-business" name="contact[Business Name]" placeholder="e.g. Apex Retail Co." required />
        </div>

        <div class="sp-form-group">
          <label for="sp-seller-category">Primary Category <span>*</span></label>
          <select id="sp-seller-category" name="contact[Category]" required>
            <option value="" disabled selected>Select Category</option>
            <option value="Electronics & Appliances">Electronics &amp; Appliances</option>
            <option value="Fashion & Apparel">Fashion &amp; Apparel</option>
            <option value="Home & Kitchen">Home &amp; Kitchen</option>
            <option value="Beauty & Personal Care">Beauty &amp; Personal Care</option>
            <option value="Books & Stationery">Books &amp; Stationery</option>
            <option value="Other">Other Categories</option>
          </select>
        </div>

        <div class="sp-form-group full-width">
          <label for="sp-seller-tax">Tax ID / Business Reg. No. <small>(Optional)</small></label>
          <input type="text" id="sp-seller-tax" name="contact[Tax ID]" placeholder="e.g. EIN, VAT, or GSTIN" />
        </div>
      </div>

      <button type="submit" class="sp-btn-submit" id="sp-submit-btn">
        <span class="btn-text">Submit Application &rarr;</span>
      </button>

    {% endform %}

    <div id="sp-success-message" class="sp-success-state" style="display: none;">
      <div class="sp-success-icon">🎉</div>
      <h3>Application Submitted!</h3>
      <p>Thank you for applying to sell on {{ shop.name }}. Our onboarding team will contact you within 3 to 5 working days.</p>
      <button type="button" class="sp-btn-outline" id="sp-success-close-btn">Close Window</button>
    </div>
  </div>
</div>

<!-- ================= SELF-CONTAINED STYLES ================= -->
<style>
  .sp-seller-hero, .sp-why-sell, .sp-control-section, .sp-process {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    padding: 64px 20px;
    box-sizing: border-box;
    color: #0f172a;
  }
  .sp-why-sell, .sp-process { background: #f8fafc; }
  .sp-container {
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 48px;
    align-items: center;
  }
  .sp-container-single { max-width: 1200px; margin: 0 auto; }

  /* Badges & Headings */
  .sp-badge, .sp-section-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: #fff7ed;
    color: #ea580c;
    border: 1px solid #fed7aa;
    padding: 6px 14px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.5px;
    text-transform: uppercase;
  }
  .sp-pulse-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #f97316;
    display: inline-block;
  }
  .sp-seller-hero h1 {
    font-size: clamp(32px, 4.5vw, 52px);
    font-weight: 800;
    line-height: 1.15;
    margin: 16px 0;
  }
  .sp-gradient-text, .sp-section-heading h2 span, .sp-benefits-left h2 span {
    background: linear-gradient(135deg, #ff9f1c 0%, #ff5f00 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .sp-seller-hero p, .sp-benefits-left p, .sp-section-heading p {
    font-size: 16px;
    color: #475569;
    line-height: 1.6;
    margin: 0 0 24px 0;
  }
  .sp-section-heading { text-align: center; max-width: 680px; margin: 0 auto 40px; }
  .sp-section-heading h2, .sp-benefits-left h2 {
    font-size: clamp(26px, 3.2vw, 38px);
    font-weight: 800;
    margin: 12px 0;
  }

  /* Buttons */
  .sp-buttons { display: flex; flex-wrap: wrap; gap: 14px; margin-bottom: 28px; }
  .sp-btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: linear-gradient(135deg, #ff9f1c 0%, #ff5f00 100%);
    color: #ffffff !important;
    text-decoration: none;
    padding: 14px 26px;
    border-radius: 12px;
    font-weight: 700;
    font-size: 15px;
    box-shadow: 0 10px 20px rgba(255, 95, 0, 0.25);
    transition: transform 0.2s ease;
  }
  .sp-btn-primary:hover { transform: translateY(-2px); }
  .sp-btn-outline {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: #ffffff;
    color: #0f172a !important;
    text-decoration: none;
    padding: 14px 24px;
    border-radius: 12px;
    border: 1.5px solid #cbd5e1;
    font-weight: 700;
    font-size: 15px;
    cursor: pointer;
    transition: border-color 0.2s ease;
  }
  .sp-btn-outline:hover { border-color: #0f172a; }

  /* Hero Features & Floating Cards */
  .sp-features { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
  .sp-feature-item { font-size: 14px; font-weight: 600; color: #334155; display: flex; align-items: center; gap: 8px; }
  .sp-check-icon { color: #16a34a; font-weight: 800; }

  .sp-image-wrapper { position: relative; }
  .sp-image-wrapper img { width: 100%; height: auto; border-radius: 20px; display: block; box-shadow: 0 20px 40px rgba(15, 23, 42, 0.12); }
  .sp-floating-card {
    position: absolute;
    background: #ffffff;
    padding: 12px 16px;
    border-radius: 14px;
    display: flex;
    align-items: center;
    gap: 10px;
    box-shadow: 0 12px 28px rgba(15, 23, 42, 0.12);
    border: 1px solid #f1f5f9;
  }
  .sp-floating-card.one { top: 20px; left: -20px; }
  .sp-floating-card.two { bottom: 24px; right: -16px; }
  .sp-floating-card.three { bottom: -18px; left: 24px; }
  .sp-floating-card strong { display: block; font-size: 14px; color: #0f172a; }
  .sp-floating-card small { font-size: 12px; color: #64748b; }

  /* Benefit Grid */
  .sp-benefit-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
  .sp-benefit-card {
    background: #ffffff;
    padding: 28px 24px;
    border-radius: 18px;
    border: 1px solid #e2e8f0;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }
  .sp-benefit-card:hover { transform: translateY(-4px); box-shadow: 0 14px 28px rgba(15, 23, 42, 0.06); }
  .sp-icon-circle {
    width: 48px; height: 48px; border-radius: 12px; background: #fff7ed;
    display: flex; align-items: center; justify-content: center; font-size: 22px; margin-bottom: 16px;
  }
  .sp-benefit-card h3 { font-size: 18px; font-weight: 700; margin: 0 0 8px; }
  .sp-benefit-card p { font-size: 14px; color: #64748b; line-height: 1.55; margin: 0; }

  /* Stacked Control Features */
  .sp-benefit-boxes-stacked { display: flex; flex-direction: column; gap: 16px; width: 100%; }
  .sp-benefit-boxes-stacked .sp-benefit-item {
    display: flex; align-items: flex-start; gap: 16px; background: #ffffff;
    padding: 20px 24px; border-radius: 16px; border: 1px solid #e2e8f0;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }
  .sp-benefit-boxes-stacked .sp-benefit-item:hover { transform: translateY(-2px); box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.08); }
  .sp-benefit-icon { font-size: 24px; flex-shrink: 0; padding: 8px; background: #f8fafc; border-radius: 10px; }
  .sp-benefit-content h3 { font-size: 16px; font-weight: 700; margin: 0 0 6px; }
  .sp-benefit-content p { font-size: 14px; color: #64748b; line-height: 1.5; margin: 0; }

  /* 5-Step Timeline */
  .sp-timeline { display: grid; grid-template-columns: repeat(5, 1fr); gap: 18px; }
  .sp-timeline-step { position: relative; }
  .sp-step-num { font-size: 13px; font-weight: 800; color: #ea580c; margin-bottom: 10px; }
  .sp-timeline-card { background: #ffffff; padding: 22px 18px; border-radius: 16px; border: 1px solid #e2e8f0; height: 100%; box-sizing: border-box; }
  .sp-timeline-icon { font-size: 24px; margin-bottom: 10px; }
  .sp-timeline-card h3 { font-size: 15px; font-weight: 700; margin: 0 0 6px; }
  .sp-timeline-card p { font-size: 13px; color: #64748b; line-height: 1.5; margin: 0; }

  /* Modal Overlay & Card */
  .sp-modal-overlay {
    position: fixed; inset: 0; background: rgba(15, 23, 42, 0.65); backdrop-filter: blur(6px);
    z-index: 9999; display: flex; align-items: center; justify-content: center; padding: 16px;
    opacity: 0; visibility: hidden; transition: opacity 0.3s ease, visibility 0.3s ease;
  }
  .sp-modal-overlay.is-active { opacity: 1; visibility: visible; }
  .sp-modal-container {
    background: #ffffff; width: 100%; max-width: 580px; max-height: 90vh; overflow-y: auto;
    border-radius: 24px; padding: 36px 32px; position: relative; box-sizing: border-box;
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
    transform: translateY(20px) scale(0.96); transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  }
  .sp-modal-overlay.is-active .sp-modal-container { transform: translateY(0) scale(1); }
  .sp-modal-close {
    position: absolute; top: 20px; right: 20px; background: #f1f5f9; border: none;
    width: 36px; height: 36px; border-radius: 50%; font-size: 22px; color: #64748b;
    cursor: pointer; display: flex; align-items: center; justify-content: center;
  }
  .sp-modal-close:hover { background: #e2e8f0; color: #0f172a; }
  .sp-modal-header { text-align: center; margin-bottom: 24px; }
  .sp-modal-header h2 { font-size: 26px; font-weight: 800; margin: 10px 0 6px; }
  .sp-modal-header h2 span { background: linear-gradient(135deg, #ff9f1c 0%, #ff5f00 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
  .sp-modal-header p { font-size: 14px; color: #64748b; margin: 0; }
  .sp-form-error { color: #ef4444; font-size: 13px; margin-bottom: 15px; text-align: center; }

  /* Form Fields */
  .sp-form-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
  .sp-form-group { display: flex; flex-direction: column; gap: 6px; }
  .sp-form-group.full-width { grid-column: span 2; }
  .sp-form-group label { font-size: 13px; font-weight: 700; color: #334155; }
  .sp-form-group label span { color: #ef4444; }
  .sp-form-group label small { color: #94a3b8; font-weight: 400; }
  .sp-form-group input, .sp-form-group select {
    width: 100%; padding: 12px 14px; border: 1.5px solid #e2e8f0; border-radius: 10px;
    font-size: 14px; font-family: inherit; color: #0f172a; background: #f8fafc;
    outline: none; box-sizing: border-box; transition: border-color 0.2s ease;
  }
  .sp-form-group input:focus, .sp-form-group select:focus {
    border-color: #ff9f1c; background: #ffffff; box-shadow: 0 0 0 3px rgba(255, 159, 28, 0.15);
  }
  .sp-btn-submit {
    width: 100%; background: linear-gradient(135deg, #ff9f1c 0%, #ff5f00 100%); color: #ffffff;
    border: none; padding: 15px; border-radius: 12px; font-size: 16px; font-weight: 700;
    cursor: pointer; margin-top: 16px; box-shadow: 0 10px 20px rgba(255, 95, 0, 0.25);
  }
  .sp-btn-submit:disabled { opacity: 0.7; cursor: not-allowed; }
  .sp-success-state { text-align: center; padding: 20px 0 10px; }
  .sp-success-icon { font-size: 48px; margin-bottom: 12px; }

  /* Responsive */
  @media (max-width: 960px) {
    .sp-container { grid-template-columns: 1fr; }
    .sp-benefit-grid { grid-template-columns: repeat(2, 1fr); }
    .sp-timeline { grid-template-columns: repeat(2, 1fr); }
  }
  @media (max-width: 640px) {
    .sp-benefit-grid, .sp-timeline, .sp-form-grid { grid-template-columns: 1fr; }
    .sp-form-group.full-width { grid-column: span 1; }
    .sp-modal-container { padding: 28px 20px; }
    .sp-image-wrapper { display: flex; flex-direction: column; gap: 10px; }
    .sp-floating-card { position: static; width: 100%; box-sizing: border-box; }
  }
</style>

<script>
document.addEventListener('DOMContentLoaded', function () {
  const GOOGLE_FORM_ACTION_URL = {{ section.settings.google_form_url | json }};
  const FORM_ENTRIES = {
    fullName: {{ section.settings.entry_full_name | json }},
    phone: {{ section.settings.entry_phone | json }},
    email: {{ section.settings.entry_email | json }},
    businessName: {{ section.settings.entry_business_name | json }},
    category: {{ section.settings.entry_category | json }},
    taxId: {{ section.settings.entry_tax_id | json }}
  };

  const modal = document.getElementById('sp-seller-modal');
  const closeModalBtn = document.getElementById('sp-close-modal');
  const successCloseBtn = document.getElementById('sp-success-close-btn');
  const sellerForm = document.getElementById('sp-seller-form');
  const submitBtn = document.getElementById('sp-submit-btn');
  const successMessage = document.getElementById('sp-success-message');
  const modalHeader = document.getElementById('sp-modal-header');

  let hasSubmitted = false;

  function openModal() {
    if (!modal) return;
    modal.classList.add('is-active');
    modal.setAttribute('aria-hidden', 'false');
    document.body.style.overflow = 'hidden';
  }

  function closeModal() {
    if (!modal) return;
    modal.classList.remove('is-active');
    modal.setAttribute('aria-hidden', 'true');
    document.body.style.overflow = '';
  }

  document.querySelectorAll('a[href="#seller-form"]').forEach(function (trigger) {
    trigger.addEventListener('click', function (e) {
      e.preventDefault();
      openModal();
    });
  });

  if (closeModalBtn) closeModalBtn.addEventListener('click', closeModal);
  if (modal) modal.addEventListener('click', function (e) { if (e.target === modal) closeModal(); });

  if (successCloseBtn) {
    successCloseBtn.addEventListener('click', function () {
      closeModal();
      setTimeout(function () {
        if (sellerForm) { sellerForm.style.display = 'block'; sellerForm.reset(); }
        if (modalHeader) modalHeader.style.display = 'block';
        if (successMessage) successMessage.style.display = 'none';
        if (submitBtn) {
          submitBtn.disabled = false;
          submitBtn.innerHTML = '<span class="btn-text">Submit Application &rarr;</span>';
        }
        hasSubmitted = false;
      }, 300);
    });
  }

  if (sellerForm) {
    sellerForm.addEventListener('submit', function (e) {
      if (hasSubmitted) return;
      hasSubmitted = true;

      // If no Google Form URL is configured, submit directly to Shopify
      if (!GOOGLE_FORM_ACTION_URL) return;

      e.preventDefault();

      if (submitBtn) {
        submitBtn.disabled = true;
        submitBtn.innerHTML = '<span class="btn-text">Submitting...</span>';
      }

      const params = new URLSearchParams();
      if (FORM_ENTRIES.fullName) params.append(FORM_ENTRIES.fullName, (document.getElementById('sp-seller-name')?.value || '').trim());
      if (FORM_ENTRIES.phone) params.append(FORM_ENTRIES.phone, (document.getElementById('sp-seller-phone')?.value || '').trim());
      if (FORM_ENTRIES.email) params.append(FORM_ENTRIES.email, (document.getElementById('sp-seller-email')?.value || '').trim());
      if (FORM_ENTRIES.businessName) params.append(FORM_ENTRIES.businessName, (document.getElementById('sp-seller-business')?.value || '').trim());
      if (FORM_ENTRIES.category) params.append(FORM_ENTRIES.category, (document.getElementById('sp-seller-category')?.value || '').trim());
      if (FORM_ENTRIES.taxId) params.append(FORM_ENTRIES.taxId, (document.getElementById('sp-seller-tax')?.value || '').trim());

      let shopifySubmitted = false;
      function finalizeShopifySubmit() {
        if (!shopifySubmitted) {
          shopifySubmitted = true;
          sellerForm.submit();
        }
      }

      const fallbackTimer = setTimeout(finalizeShopifySubmit, 800);

      fetch(GOOGLE_FORM_ACTION_URL, {
        method: 'POST',
        mode: 'no-cors',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: params.toString()
      })
      .then(function () {
        clearTimeout(fallbackTimer);
        finalizeShopifySubmit();
      })
      .catch(function (err) {
        console.error('Google Form dispatch error:', err);
        clearTimeout(fallbackTimer);
        finalizeShopifySubmit();
      });
    });
  }
});
</script>

{% schema %}
{
  "name": "Become a Seller Page",
  "settings": [
    {
      "type": "header",
      "content": "Hero Content"
    },
    {
      "type": "text",
      "id": "hero_badge",
      "label": "Hero Badge Text",
      "default": "Join Our Growing Marketplace"
    },
    {
      "type": "textarea",
      "id": "hero_subtitle",
      "label": "Hero Subtitle",
      "default": "Reach new customers, streamline product management, and scale your brand with timely payouts and dedicated seller support."
    },
    {
      "type": "image_picker",
      "id": "hero_image",
      "label": "Hero Image (Optional)"
    },
    {
      "type": "header",
      "content": "Google Forms / Sheets Sync"
    },
    {
      "type": "text",
      "id": "google_form_url",
      "label": "Google Form Action URL (ends in /formResponse)",
      "info": "Leave blank to only send Shopify email notifications."
    },
    {
      "type": "text",
      "id": "entry_full_name",
      "label": "Entry ID: Full Name",
      "placeholder": "entry.1234567890"
    },
    {
      "type": "text",
      "id": "entry_phone",
      "label": "Entry ID: Phone Number",
      "placeholder": "entry.1234567890"
    },
    {
      "type": "text",
      "id": "entry_email",
      "label": "Entry ID: Email Address",
      "placeholder": "entry.1234567890"
    },
    {
      "type": "text",
      "id": "entry_business_name",
      "label": "Entry ID: Business Name",
      "placeholder": "entry.1234567890"
    },
    {
      "type": "text",
      "id": "entry_category",
      "label": "Entry ID: Primary Category",
      "placeholder": "entry.1234567890"
    },
    {
      "type": "text",
      "id": "entry_tax_id",
      "label": "Entry ID: Tax ID / Business Reg.",
      "placeholder": "entry.1234567890"
    }
  ],
  "presets": [
    {
      "name": "Become a Seller Page"
    }
  ]
}
{% endschema %}

```

---

## Step 3: Create the Page Template & Connect Your Google Form

1. Go to **Online Store → Themes → Customize**.
2. In the top center dropdown, click **Pages → Create template**.
3. Name the template `become-a-seller` (based on `Default page`).
4. Hide the default **Page** content block, click **Add section**, and select **Become a Seller Page**.
5. Click the section in the left sidebar and paste your **Google Form Action URL** and the 6 **Entry IDs** from Step 1. Click **Save**.
6. In Shopify Admin, go to **Online Store → Pages → Add page**:
* **Title:** `Become a Seller` (this creates the URL `/pages/become-a-seller`)
* **Theme template:** Select `become-a-seller`
* Click **Save**.



---

## Step 4: Add the Homepage Seller CTA Banner

Now add the compact promotional banner so visitors on your homepage can jump directly to your new seller page.

1. Go to **Online Store → Themes → ... → Edit code**.
2. In the **Sections** folder, click **Add a new section** and name it `seller-cta-banner.liquid`.
3. Paste the generic, customizable banner code below:

```liquid
{% comment %}
  Generic Homepage "Become a Seller" CTA Banner
  - Responsive horizontal strip with ambient glow and hover dynamics
  - Fully customizable via Shopify Theme Editor
{% endcomment %}

<a href="{{ section.settings.link_url | default: '/pages/become-a-seller' }}" class="scb-strip-wrapper" aria-label="{{ section.settings.button_label }} on {{ shop.name }}">
  <div class="scb-amber-orb scb-orb-left"></div>
  <div class="scb-amber-orb scb-orb-right"></div>

  <div class="scb-strip-container">
    <!-- Left Icon -->
    <div class="scb-icon-side scb-icon-left" aria-hidden="true">
      <svg class="scb-svg-icon" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="24" width="44" height="30" rx="6" fill="#f59e0b" stroke="#1c1b1b" stroke-width="3"/>
        <path d="M8 24L14 12H50L56 24H8Z" fill="#fde68a" stroke="#1c1b1b" stroke-width="3" stroke-linejoin="round"/>
        <rect x="25" y="34" width="14" height="20" rx="3" fill="#1c1b1b"/>
      </svg>
    </div>

    <!-- Center Content -->
    <div class="scb-strip-content">
      {% if section.settings.badge_text != blank %}
        <div class="scb-banner-badge">
          <span class="scb-pill-text">{{ section.settings.badge_text }}</span>
        </div>
      {% endif %}

      <h2 class="scb-strip-title">
        {{ section.settings.heading_main }}
        <span class="scb-gold-gradient">{{ section.settings.heading_highlight }}</span>
      </h2>

      <p class="scb-strip-sub">
        {{ section.settings.subtext | replace: '[shop_name]', shop.name }}
      </p>

      <div class="scb-action-btn-wrap">
        <span class="scb-action-btn">
          {{ section.settings.button_label }} <span class="scb-arrow">&rarr;</span>
        </span>
      </div>
    </div>

    <!-- Right Icon -->
    <div class="scb-icon-side scb-icon-right" aria-hidden="true">
      <svg class="scb-svg-icon" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M32 10C42 18 46 30 44 44L32 52L20 44C18 30 22 18 32 10Z" fill="#f59e0b" stroke="#1c1b1b" stroke-width="3" stroke-linejoin="round"/>
        <circle cx="32" cy="28" r="6" fill="#fde68a" stroke="#1c1b1b" stroke-width="3"/>
        <path d="M20 38L12 46L20 44M44 38L52 46L44 44" stroke="#f59e0b" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </div>
  </div>
</a>

<style>
  .scb-strip-wrapper {
    position: relative;
    display: block;
    width: 100%;
    text-decoration: none;
    background: radial-gradient(ellipse 85% 65% at 50% 50%, #5a1a12 0%, #3f0f2d 42%, #2a082e 78%, #140217 100%);
    border-radius: 20px;
    padding: 44px 28px;
    min-height: 200px;
    box-sizing: border-box;
    overflow: hidden;
    border: 1px solid rgba(212, 139, 12, 0.32);
    box-shadow: 0 16px 40px -10px rgba(0, 0, 0, 0.7);
    margin: 24px 0;
    cursor: pointer;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
  }
  .scb-strip-wrapper:hover {
    transform: translateY(-3px);
    border-color: rgba(245, 158, 11, 0.8);
    box-shadow: 0 20px 48px -10px rgba(212, 139, 12, 0.35);
  }
  .scb-amber-orb {
    position: absolute;
    width: 320px;
    height: 320px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(212, 139, 12, 0.25) 0%, rgba(212, 139, 12, 0) 70%);
    filter: blur(50px);
    pointer-events: none;
    transition: transform 0.5s ease-out;
  }
  .scb-orb-left { top: -80px; left: -80px; }
  .scb-orb-right { bottom: -80px; right: -80px; }
  .scb-strip-wrapper:hover .scb-orb-left { transform: translate(35px, 25px) scale(1.15); }
  .scb-strip-wrapper:hover .scb-orb-right { transform: translate(-35px, -25px) scale(1.15); }

  .scb-strip-container {
    position: relative;
    z-index: 2;
    max-width: 1250px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
  }
  .scb-icon-side {
    flex-shrink: 0;
    width: 72px;
    height: 72px;
    animation: scbFloat 3.2s ease-in-out infinite;
  }
  .scb-icon-right { animation-delay: -1.6s; }
  .scb-svg-icon {
    width: 100%;
    height: 100%;
    filter: drop-shadow(0 4px 10px rgba(245, 158, 11, 0.45));
    transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
  }
  .scb-strip-wrapper:hover .scb-svg-icon { transform: translateY(-6px) scale(1.12); }

  @keyframes scbFloat {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-7px); }
  }

  .scb-strip-content {
    flex-grow: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    width: 100%;
  }
  .scb-banner-badge {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 16px auto;
    padding: 8px 24px;
    background: rgba(212, 139, 12, 0.16);
    border: 1px solid rgba(212, 139, 12, 0.45);
    border-radius: 999px;
    color: #facc15;
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 0.8px;
    text-transform: uppercase;
    backdrop-filter: blur(6px);
  }
  .scb-strip-title {
    margin: 0;
    color: #ffffff;
    font-family: Georgia, "Times New Roman", serif;
    font-size: clamp(22px, 3.2vw, 34px);
    font-weight: 700;
    line-height: 1.25;
  }
  .scb-gold-gradient {
    background: linear-gradient(135deg, #f59e0b 20%, #d48b0c 60%, #fed7aa 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .scb-strip-sub {
    margin: 10px 0 16px 0;
    color: #cbd5e1;
    font-size: clamp(14px, 1.4vw, 16px);
    line-height: 1.5;
    max-width: 760px;
  }
  .scb-action-btn-wrap { margin-top: 4px; display: flex; justify-content: center; width: 100%; }
  .scb-action-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 22px;
    background: rgba(212, 139, 12, 0.18);
    border: 1px solid rgba(245, 158, 11, 0.5);
    border-radius: 999px;
    color: #f59e0b;
    font-size: clamp(13.5px, 1.5vw, 15.5px);
    font-weight: 700;
    transition: all 0.3s ease;
  }
  .scb-arrow { display: inline-block; transition: transform 0.3s ease; }
  .scb-strip-wrapper:hover .scb-action-btn {
    background: #d48b0c;
    color: #ffffff;
    border-color: #f59e0b;
    box-shadow: 0 4px 16px rgba(212, 139, 12, 0.5);
  }
  .scb-strip-wrapper:hover .scb-arrow { transform: translateX(4px); }

  @media (max-width: 768px) {
    .scb-strip-wrapper { padding: 26px 14px; min-height: auto; border-radius: 16px; }
    .scb-strip-container { gap: 8px; }
    .scb-icon-side { width: 42px; height: 42px; }
    .scb-banner-badge { font-size: 10px; padding: 4px 12px; margin-bottom: 10px; }
    .scb-strip-title { font-size: 18px; }
    .scb-strip-sub { font-size: 12.5px; margin: 6px 0 12px; }
    .scb-action-btn { font-size: 12.5px; padding: 6px 14px; }
  }
</style>

{% schema %}
{
  "name": "Seller CTA Banner",
  "tag": "section",
  "class": "section-seller-cta-banner",
  "settings": [
    {
      "type": "url",
      "id": "link_url",
      "label": "Banner Link (e.g. /pages/become-a-seller)"
    },
    {
      "type": "text",
      "id": "badge_text",
      "label": "Top Pill Badge",
      "default": "Partner Program • Sell With Us 🌐"
    },
    {
      "type": "text",
      "id": "heading_main",
      "label": "Heading (White Text)",
      "default": "Grow Your Brand,"
    },
    {
      "type": "text",
      "id": "heading_highlight",
      "label": "Heading (Gold Gradient)",
      "default": "Reach Customers Everywhere."
    },
    {
      "type": "textarea",
      "id": "subtext",
      "label": "Subtext (use [shop_name] for your store name)",
      "default": "Connecting independent creators and trusted brands to active shoppers. Join [shop_name] and become a seller today."
    },
    {
      "type": "text",
      "id": "button_label",
      "label": "Button Label",
      "default": "Become a Seller"
    }
  ],
  "presets": [
    {
      "name": "Seller CTA Banner"
    }
  ]
}
{% endschema %}

```

4. Go to **Online Store → Themes → Customize** on your **Home page**, click **Add section → Seller CTA Banner**, link it to your `/pages/become-a-seller` page, and click **Save**.

---

## Step 5: Test Both Channels

1. Visit your homepage, click the **Seller CTA Banner**, and confirm it opens `/pages/become-a-seller`.
2. Click **Start Selling Now** to open the popup modal, fill in test details, and submit.
3. Verify three things:
* The modal switches to the **Application Submitted!** confirmation state.
* A new row appears in your linked **Google Sheet**.
* A new contact email arrives in your **Shopify Store Email** inbox (configured under *Settings → Store details*).

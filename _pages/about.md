---
permalink: /
layout: home
title: "Yang Song | Machine Learning Researcher"
excerpt: "Yang Song develops Bayesian and agentic AI methods for science and health."
author_profile: false
ilora_proceedings_url: "https://proceedings.mlr.press/v306/song26ad.html"
thesis_title: "Synapo: Contrastive Character Learning for Image-Based Phylogenetic Inference"
thesis_pdf_url: "https://curis.ku.dk/ws/files/592369911/master_thesis_Yang_Song.pdf"
thesis_library_url: "https://soeg.kb.dk/discovery/fulldisplay?docid=alma99128980473005763&context=L&vid=45KBDK_KGL:KGL&lang=en&search_scope=MyInst_and_CI&adaptor=Local%20Search%20Engine&tab=Everything&query=any,contains,synapo"
redirect_from:
  - /about/
  - /about.html
---

<section class="home-hero" id="about" aria-labelledby="hero-title">
  <div class="home-hero__heading">
    <a class="status-pill" href="#contact"><span class="status-pill__dot" aria-hidden="true"></span>Open to PhD positions · Spring/Summer 2027</a>
    <h1 id="hero-title">Hello, I’m <span>Yang Song</span> <small>(宋扬)</small>.</h1>
    <p class="home-hero__role">
      <span>MSc student, University of Copenhagen</span>
      <span>Copenhagen, Denmark</span>
    </p>
  </div>
  <div class="home-hero__copy">
    <p class="home-hero__lead">I develop Bayesian and agentic AI methods for scientific and biomedical problems.</p>
    <p>I study <strong>IT and Cognition</strong> at the <strong>University of Copenhagen</strong>. My work spans Bayesian machine learning, AI agents, foundation models, and healthcare data science.</p>
    <div class="interest-list" aria-label="Research interests">
      <span>Bayesian ML</span>
      <span>AI Agents</span>
      <span>Foundation Models</span>
      <span>AI for Science</span>
      <span>Healthcare AI</span>
    </div>
    <div class="profile-links" aria-label="Academic and professional profiles">
      <a href="https://scholar.google.com/citations?user=93TZDEsAAAAJ&hl=en" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar" aria-hidden="true"></i><span>Google Scholar</span></a>
      <a href="https://github.com/yangsong-research" target="_blank" rel="noopener noreferrer"><svg class="social-logo" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 .7A11.5 11.5 0 0 0 8.36 23.1c.58.11.79-.25.79-.56v-2.23c-3.22.7-3.9-1.37-3.9-1.37-.53-1.34-1.29-1.7-1.29-1.7-1.05-.72.08-.71.08-.71 1.17.08 1.78 1.2 1.78 1.2 1.04 1.78 2.72 1.27 3.38.97.1-.75.4-1.27.74-1.56-2.57-.29-5.27-1.29-5.27-5.68 0-1.26.45-2.28 1.19-3.09-.12-.29-.52-1.47.11-3.05 0 0 .97-.31 3.16 1.18A10.9 10.9 0 0 1 12 6.11c.98 0 1.95.13 2.87.39 2.19-1.49 3.16-1.18 3.16-1.18.63 1.58.23 2.76.11 3.05.74.81 1.19 1.83 1.19 3.09 0 4.4-2.71 5.38-5.29 5.67.42.36.79 1.06.79 2.14v3.27c0 .31.21.68.8.56A11.5 11.5 0 0 0 12 .7Z"/></svg><span>GitHub</span></a>
      <a href="https://www.linkedin.com/in/yang-song-60365931a/" target="_blank" rel="noopener noreferrer"><svg class="social-logo" viewBox="0 0 24 24" aria-hidden="true"><path d="M20.45 20.45h-3.56v-5.57c0-1.33-.02-3.04-1.85-3.04-1.86 0-2.14 1.45-2.14 2.94v5.67H9.34V8.99h3.41v1.57h.05a3.75 3.75 0 0 1 3.37-1.85c3.6 0 4.27 2.37 4.27 5.46v6.28ZM5.32 7.42a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12Zm1.78 13.03H3.54V8.99H7.1v11.46Z"/></svg><span>LinkedIn</span></a>
    </div>
  </div>
  <figure class="home-portrait">
    <img src="{{ '/images/yang-song.jpg' | relative_url }}" alt="Portrait of Yang Song">
    <figcaption>Photo taken at ICML 2026.</figcaption>
  </figure>
</section>

<section class="home-section" id="publications" aria-labelledby="publications-title">
  <div class="section-heading">
    <p class="section-number">01</p>
    <div>
      <p class="eyebrow">Research output</p>
      <h2 id="publications-title">Featured research</h2>
    </div>
  </div>
  <div class="paper-list">
    <article class="paper-card">
      <a class="paper-visual" href="{{ page.ilora_proceedings_url }}" target="_blank" rel="noopener noreferrer" aria-label="Open iLoRA in the ICML 2026 proceedings">
        <img src="{{ '/images/ilora-framework.png' | relative_url }}" alt="Framework overview of iLoRA">
      </a>
      <div class="paper-copy">
        <p class="publication-status">ICML 2026</p>
        <h3><a href="{{ page.ilora_proceedings_url }}" target="_blank" rel="noopener noreferrer">iLoRA: Bayesian Low-Rank Adaptation with Latent Interaction Graphs for Microbiome Diagnosis</a></h3>
        <p class="paper-authors"><strong>Yang Song</strong>, Yixuan Zhang, Lingfa Meng, Tongyuan Hu, Haizhou Shi, Hao Wang, Samir Bhatt, and Hengguan Huang.</p>
        <p>Bayesian graph-conditioned LoRA for jointly learning diagnostic predictions, latent interaction structures, and calibrated uncertainty.</p>
        <a class="paper-link" href="{{ page.ilora_proceedings_url }}" target="_blank" rel="noopener noreferrer"><i class="fas fa-book-open" aria-hidden="true"></i> Proceedings</a>
      </div>
    </article>
    <article class="paper-card" id="synapo">
      <a class="paper-visual" href="{{ page.thesis_pdf_url }}" target="_blank" rel="noopener noreferrer" aria-label="Open Synapo (PDF)">
        <img src="{{ '/images/synapo-framework.png' | relative_url }}" alt="Synapo learns visual traits from specimen photographs and uses them to infer an evolutionary tree." loading="lazy">
      </a>
      <div class="paper-copy">
        <p class="publication-status">Master’s thesis · 2026</p>
        <h3><a href="{{ page.thesis_pdf_url }}" target="_blank" rel="noopener noreferrer">{{ page.thesis_title }}</a></h3>
        <p class="paper-authors"><strong>Yang Song</strong></p>
        <p>Synapo learns which traits in specimen photographs help distinguish competing evolutionary trees. It achieved lower quartet error than image-based baselines on synthetic organisms, fish, and rove beetles.</p>
        <a class="paper-link" href="{{ page.thesis_library_url | escape }}" target="_blank" rel="noopener noreferrer"><i class="fas fa-building-columns" aria-hidden="true"></i> Royal Danish Library</a>
      </div>
    </article>
    <article class="paper-card">
      <a class="paper-visual" href="https://arxiv.org/abs/2606.09433" target="_blank" rel="noopener noreferrer" aria-label="Open SLD on arXiv">
        <img src="{{ '/images/sld-framework.png' | relative_url }}" alt="Method overview of Subset Lattice Distillation">
      </a>
      <div class="paper-copy">
        <p class="publication-status">Preprint · 2026</p>
        <h3>Evidence Acquisition and Stopping via Lattice Distillation</h3>
        <p class="paper-authors">Yixuan Zhang, <strong>Yang Song</strong>, Jiayi Zhang, Jingqi Sun, Hao Wang, Samir Bhatt, and Hengguan Huang.</p>
        <p>Subset Lattice Distillation: planning cost-aware query/stop decisions over evidence-subset lattices and distilling them into an online controller, evaluated on influenza monitoring.</p>
        <a class="paper-link" href="https://arxiv.org/abs/2606.09433" target="_blank" rel="noopener noreferrer"><i class="ai ai-arxiv" aria-hidden="true"></i> arXiv:2606.09433</a>
      </div>
    </article>
  </div>
</section>

<section class="home-section" id="experience" aria-labelledby="experience-title">
  <div class="section-heading">
    <p class="section-number">02</p>
    <div>
      <p class="eyebrow">Background</p>
      <h2 id="experience-title">Education & experience</h2>
    </div>
  </div>
  <div class="timeline">
    <article class="timeline-item">
      <p class="timeline-date">May 2026 — Present</p>
      <div>
        <h3>Data Scientist</h3>
        <p class="timeline-place"><a href="https://deepdelved.com/" target="_blank" rel="noopener noreferrer">Deep Delved</a> · Denmark</p>
        <p>Working with <a href="https://lingfameng.com/en/" target="_blank" rel="noopener noreferrer">Lingfa Meng</a> on battery energy storage system (BESS) benchmarking and automated reporting.</p>
      </div>
    </article>
    <article class="timeline-item">
      <p class="timeline-date">Jun 2026 — Aug 2026</p>
      <div>
        <h3>Research Assistant</h3>
        <p class="timeline-place">School of Data Science, The Chinese University of Hong Kong, Shenzhen · Full-time</p>
        <p>Supervised by <a href="https://daizhongxiang.github.io/" target="_blank" rel="noopener noreferrer">Asst. Prof. Zhongxiang Dai</a>.</p>
      </div>
    </article>
    <article class="timeline-item">
      <p class="timeline-date">2024 — Present</p>
      <div>
        <h3>MSc in IT and Cognition</h3>
        <p class="timeline-place">University of Copenhagen · Denmark</p>
        <p>I earned <strong>12/12</strong> for my thesis, <a href="{{ page.thesis_pdf_url }}" target="_blank" rel="noopener noreferrer"><em>{{ page.thesis_title }}</em></a>. My supervisors were <a href="https://scholar.google.com/citations?user=-vGMjmwAAAAJ&amp;hl=en" target="_blank" rel="noopener noreferrer">Prof. Anders Krogh</a> and <a href="https://sites.google.com/view/huanghengguan?usp=sharing" target="_blank" rel="noopener noreferrer">Asst. Prof. Hengguan Huang</a>.</p>
      </div>
    </article>
    <article class="timeline-item">
      <p class="timeline-date">2019 — 2023</p>
      <div>
        <h3>BSc(Eng) in Internet of Things Engineering</h3>
        <p class="timeline-place">Queen Mary University of London & Beijing University of Posts and Telecommunications</p>
        <p>Joint programme. My undergraduate thesis, <em>Real-time Behaviour Anomaly Detection for Industrial Robot Arms on Edge Computing</em>, was supervised by <a href="https://scholar.google.com/citations?user=HZ10QK4AAAAJ&amp;hl=en&amp;oi=ao" target="_blank" rel="noopener noreferrer">Prof. Jonathan Loo</a>.</p>
      </div>
    </article>
    <article class="timeline-item">
      <p class="timeline-date">2022 — 2023</p>
      <div>
        <h3>Early industry experience</h3>
        <p class="timeline-place">AI healthcare · Cloud infrastructure · Medical imaging</p>
        <p>Worked across product, data, and back-end engineering roles, contributing to healthcare AI products, IoT infrastructure, and medical image annotation systems.</p>
      </div>
    </article>
  </div>
</section>

<section class="home-section" id="awards" aria-labelledby="awards-title">
  <div class="section-heading">
    <p class="section-number">03</p>
    <div>
      <p class="eyebrow">Recognition</p>
      <h2 id="awards-title">Awards & service</h2>
    </div>
  </div>
  <div class="timeline">
    <article class="timeline-item">
      <p class="timeline-date">2026</p>
      <div>
        <h3>Danish Data Science Academy (DDSA) <a href="https://ddsa.dk/travelgrants/" target="_blank" rel="noopener noreferrer">Travel Grants</a></h3>
        <p>Awarded funding to attend ICML 2026.</p>
      </div>
    </article>
    <article class="timeline-item">
      <p class="timeline-date">2026</p>
      <div>
        <h3>Reviewer</h3>
        <p>ICLR 2027 · ACL Rolling Review (ARR)</p>
      </div>
    </article>
  </div>
</section>

<section class="contact-panel" id="contact" aria-labelledby="contact-title">
  <p class="eyebrow">Let’s connect</p>
  <h2 id="contact-title">Research, collaboration, or PhD opportunities.</h2>
  <p>I am especially interested in PhD opportunities beginning in Spring or Summer 2027.</p>
  <div class="email-list" aria-label="Email addresses">
    <p><span>University</span> rkm483 [at] alumni [dot] ku [dot] dk</p>
    <p><span>Personal</span> yangsong [dot] dk [at] gmail [dot] com</p>
  </div>
</section>

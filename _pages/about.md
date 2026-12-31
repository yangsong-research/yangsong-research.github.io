---
permalink: /
layout: home
title: "Yang Song | Machine Learning Researcher"
excerpt: "Yang Song develops Bayesian and agentic AI methods for science and health."
author_profile: false
ucph_url: "https://www.ku.dk/en"
it_cognition_url: "https://www.ku.dk/studies/masters/it-and-cognition"
ilora_pdf_url: "https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/song26ad/song26ad.pdf"
ilora_proceedings_url: "https://proceedings.mlr.press/v306/song26ad.html"
synapo_arxiv: "2612.46814"
phylobandits_arxiv: "2612.41627"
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
    <p>I study <a href="{{ page.it_cognition_url }}" target="_blank" rel="noopener noreferrer"><strong>IT and Cognition</strong></a> at the <a href="{{ page.ucph_url }}" target="_blank" rel="noopener noreferrer"><strong>University of Copenhagen</strong></a>. My work spans Bayesian machine learning, AI agents, foundation models, and healthcare data science.</p>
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
    <article class="paper-card" id="ilora">
      <div class="paper-visual">
        <img src="{{ '/images/ilora-framework.png' | relative_url }}" alt="Framework overview of iLoRA">
      </div>
      <div class="paper-copy">
        <p class="publication-status">ICML 2026</p>
        <h3><a class="paper-pdf" href="{{ page.ilora_pdf_url }}" target="_blank" rel="noopener noreferrer" title="Open PDF"><span class="paper-title">iLoRA: Bayesian Low-Rank Adaptation with Latent Interaction Graphs for Microbiome Diagnosis</span><span class="visually-hidden"> (PDF)</span></a></h3>
        <p class="paper-authors"><strong>Yang Song</strong>, Yixuan Zhang, Lingfa Meng, Tongyuan Hu, Haizhou Shi, Hao Wang, Samir Bhatt, and Hengguan Huang.</p>
        <p>Bayesian graph-conditioned LoRA for jointly learning diagnostic predictions, latent interaction structures, and calibrated uncertainty.</p>
        <a class="paper-link" href="{{ page.ilora_proceedings_url }}" target="_blank" rel="noopener noreferrer"><i class="fas fa-book-open" aria-hidden="true"></i> Proceedings</a>
      </div>
    </article>
    <article class="paper-card" id="synapo">
      <div class="paper-visual">
        <img src="{{ '/images/synapo-framework.png' | relative_url }}" alt="Synapo learns visual traits from specimen photographs and uses them to infer an evolutionary tree." loading="lazy">
      </div>
      <div class="paper-copy">
        <p class="publication-status">arXiv / Thesis · 2026</p>
        <h3><a class="paper-pdf" href="https://arxiv.org/pdf/{{ page.synapo_arxiv }}" target="_blank" rel="noopener noreferrer" title="Open PDF"><span class="paper-title">{{ page.thesis_title }}</span><span class="visually-hidden"> (PDF)</span></a></h3>
        <p class="paper-authors"><strong>Yang Song</strong>, Yan Li, Lingfa Meng, Zhongxiang Dai, Samir Bhatt, and Hengguan Huang.</p>
        <p>A phylogenetic Boltzmann machine that learns visual characters from specimen photographs by contrasting alternative tree topologies.</p>
        <div class="paper-links">
          <a class="paper-link" href="https://arxiv.org/abs/{{ page.synapo_arxiv }}" target="_blank" rel="noopener noreferrer" aria-label="Synapo on arXiv"><i class="ai ai-arxiv" aria-hidden="true"></i> arXiv</a>
          <a class="paper-link" href="{{ page.thesis_library_url | escape }}" target="_blank" rel="noopener noreferrer"><i class="fas fa-building-columns" aria-hidden="true"></i> Royal Danish Library</a>
        </div>
      </div>
    </article>
    <article class="paper-card" id="phylobandits">
      <div class="paper-visual">
        <img src="{{ '/images/phylobandits-framework.png' | relative_url }}" alt="PhyloBandits weighs the cost, coverage, and accuracy of five routes for inferring evolutionary relationships." loading="lazy">
      </div>
      <div class="paper-copy">
        <p class="publication-status">arXiv · 2026</p>
        <h3><a class="paper-pdf" href="https://arxiv.org/pdf/{{ page.phylobandits_arxiv }}" target="_blank" rel="noopener noreferrer" title="Open PDF"><span class="paper-title">PhyloBandits: Contextual Bandits with Action-Dependent Support for Evidence-Adaptive Phylogenetic Inference</span><span class="visually-hidden"> (PDF)</span></a></h3>
        <p class="paper-authors"><strong>Yang Song</strong>, Lingfa Meng, Hao Wang, Samir Bhatt, and Hengguan Huang.</p>
        <p>PhyloBandits chooses which evidence to collect within a budget by estimating how many evolutionary relationships each method can resolve and how accurately.</p>
        <a class="paper-link" href="https://arxiv.org/abs/{{ page.phylobandits_arxiv }}" target="_blank" rel="noopener noreferrer" aria-label="PhyloBandits on arXiv"><i class="ai ai-arxiv" aria-hidden="true"></i> arXiv</a>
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
        <p class="timeline-place"><a href="https://sds.cuhk.edu.cn/en" target="_blank" rel="noopener noreferrer">School of Data Science</a>, <a href="https://www.cuhk.edu.cn/en" target="_blank" rel="noopener noreferrer">The Chinese University of Hong Kong, Shenzhen</a> · Full-time</p>
        <p>Supervised by <a href="https://daizhongxiang.github.io/" target="_blank" rel="noopener noreferrer">Asst. Prof. Zhongxiang Dai</a>.</p>
      </div>
    </article>
    <article class="timeline-item">
      <p class="timeline-date">2024 — Present</p>
      <div>
        <h3><a href="{{ page.it_cognition_url }}" target="_blank" rel="noopener noreferrer">MSc in IT and Cognition</a></h3>
        <p class="timeline-place"><a href="{{ page.ucph_url }}" target="_blank" rel="noopener noreferrer">University of Copenhagen</a> · Denmark</p>
        <p>I earned <strong>12/12</strong> for my master’s thesis, <a href="{{ page.thesis_pdf_url }}" target="_blank" rel="noopener noreferrer"><em>{{ page.thesis_title }}</em></a>. My supervisors were <a href="https://scholar.google.com/citations?user=-vGMjmwAAAAJ&amp;hl=en" target="_blank" rel="noopener noreferrer">Prof. Anders Krogh</a> and <a href="https://sites.google.com/view/huanghengguan?usp=sharing" target="_blank" rel="noopener noreferrer">Asst. Prof. Hengguan Huang</a>. The thesis is available through the <a href="{{ page.thesis_library_url | escape }}" target="_blank" rel="noopener noreferrer">Royal Danish Library</a>.</p>
      </div>
    </article>
    <article class="timeline-item">
      <p class="timeline-date">2019 — 2023</p>
      <div>
        <h3><a href="https://curriculum.qmul.ac.uk/course/2026/U900163" target="_blank" rel="noopener noreferrer">BSc(Eng) in Internet of Things Engineering</a></h3>
        <p class="timeline-place"><a href="https://www.qmul.ac.uk/" target="_blank" rel="noopener noreferrer">Queen Mary University of London</a> &amp; <a href="https://english.bupt.edu.cn/" target="_blank" rel="noopener noreferrer">Beijing University of Posts and Telecommunications</a></p>
        <p>As part of the <a href="https://www.qmul.ac.uk/global/partnerships/jointprogrammes/bupt/" target="_blank" rel="noopener noreferrer">joint programme</a>, I completed my undergraduate thesis, <em>Real-time Behaviour Anomaly Detection for Industrial Robot Arms on Edge Computing</em>, under the supervision of <a href="https://scholar.google.com/citations?user=HZ10QK4AAAAJ&amp;hl=en" target="_blank" rel="noopener noreferrer">Prof. Jonathan Loo</a>.</p>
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

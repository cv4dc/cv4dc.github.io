---
layout: 2026_default
year: 2026
title: Schedule
---

<style>
  .pg { --navy: #13426b; --red: #c0213b; --cream: #fbf6e6; --ink: #1f2933; --muted: #6b7380; --line: #e4e7ec; color: var(--ink); max-width: 920px; margin: 0 auto; padding-bottom: 56px; }
  .pg-photos { display: flex; align-items: center; justify-content: space-between; gap: 12px; background: var(--navy); color: #fff; border-radius: 10px; padding: 14px 18px; margin: 8px 0 16px; }
  .pg-photos a { color: #fff; font-weight: 600; background: var(--red); border-radius: 999px; padding: 6px 16px; white-space: nowrap; text-decoration: none; }
  .pg-photos a:hover { opacity: .9; color: #fff; }
  .pg-facts { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin: 8px 0 32px; }
  .pg-fact { background: var(--cream); border-radius: 10px; padding: 14px 16px; border-top: 3px solid var(--navy); }
  .pg-fact i { color: var(--red); margin-right: 6px; }
  .pg-fact .k { font-size: 12px; text-transform: uppercase; letter-spacing: .06em; color: var(--muted); font-weight: 600; }
  .pg-fact .v { font-size: 17px; font-weight: 600; color: var(--navy); margin-top: 4px; line-height: 1.3; }
  .pg-fact .s { font-size: 13px; color: var(--muted); }

  .pg-row { display: grid; grid-template-columns: 128px 1fr; gap: 20px; position: relative; }
  .pg-time { text-align: right; font-variant-numeric: tabular-nums; font-weight: 600; color: var(--navy); padding-top: 14px; font-size: 15px; white-space: nowrap; }
  .pg-time small { display: block; font-weight: 400; color: var(--muted); font-size: 13px; }
  .pg-body { border-left: 2px solid var(--line); padding: 10px 0 10px 24px; position: relative; }
  .pg-body::before { content: ""; position: absolute; left: -7px; top: 19px; width: 12px; height: 12px; border-radius: 50%; background: #fff; border: 2px solid var(--navy); }
  .pg-title { font-size: 17px; font-weight: 600; margin: 4px 0 0; }
  .pg-sub { color: var(--muted); font-size: 15px; }

  .pg-break .pg-body::before { border-color: #c5cad3; }
  .pg-break .pg-title { font-weight: 400; color: var(--muted); font-size: 15px; }
  .pg-break .pg-time { color: var(--muted); font-weight: 400; }

  .pg-keynote .pg-body::before { background: var(--red); border-color: var(--red); }
  .pg-keynote .pg-card { background: var(--cream); border-radius: 10px; padding: 12px 16px; }
  .pg-tag { display: inline-block; font-size: 11px; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; color: var(--red); }

  .pg-session .pg-body::before { background: var(--navy); }
  .pg-card.session { border: 1px solid var(--line); border-radius: 12px; overflow: hidden; box-shadow: 0 1px 2px rgba(16,24,40,.04); }
  .pg-card.session header { background: var(--navy); color: #fff; padding: 12px 18px; }
  .pg-card.session header .pg-tag { color: #f6c7cf; }
  .pg-card.session header h3 { font-size: 18px; margin: 2px 0 0; font-weight: 600; }
  .pg-talk { display: grid; grid-template-columns: 56px 1fr auto; gap: 12px; align-items: start; padding: 11px 18px; border-top: 1px solid var(--line); }
  .pg-talk:first-of-type { border-top: 0; }
  .pg-talk .t { font-variant-numeric: tabular-nums; color: var(--muted); font-size: 14px; }
  .pg-talk .n { font-size: 15.5px; line-height: 1.4; }
  .pg-talk .t { padding-top: 1px; }
  .pg-talk.sponsor { background: #f7f8fa; }
  .pg-talk.sponsor .n { color: var(--muted); font-style: italic; }
  .pg-spot { font-size: 12px; font-weight: 600; color: var(--navy); background: #e8eff6; border-radius: 999px; padding: 3px 10px; white-space: nowrap; }

  .pg-highlight .pg-body::before { background: var(--red); border-color: var(--red); }
  .pg-highlight .pg-title i { color: #d9a400; }

  @media (max-width: 720px) {
    .pg-facts { grid-template-columns: 1fr 1fr; }
    .pg-row { grid-template-columns: 1fr; gap: 0; }
    .pg-time { text-align: left; padding: 14px 0 0 24px; border-left: 2px solid var(--line); }
    .pg-time small { display: inline; margin-left: 6px; }
    .pg-body { padding-top: 4px; }
    .pg-body::before { top: -18px; }
    .pg-talk { grid-template-columns: 46px 1fr; padding: 10px 14px; }
    .pg-talk { align-items: start; }
    .pg-talk .t { padding-top: 2px; }
    .pg-talk .pg-spot { grid-column: 2; justify-self: start; }
  }
</style>

<div class="pg">

<div class="pg-photos"><span><i class="fas fa-camera"></i>&nbsp; Photos from the workshop are up</span><a href="https://photos.app.goo.gl/vBxBp1v8qwoREy8j6" target="_blank" rel="noopener">View photos</a></div>

<div class="pg-facts">
  <div class="pg-fact"><div class="k"><i class="far fa-calendar"></i>Date</div><div class="v">December 14, 2026</div><div class="s">Full day, Osaka</div></div>
  <div class="pg-fact"><div class="k"><i class="fas fa-microphone"></i>Talks</div><div class="v">Room 1002</div><div class="s">8 min talk + 2 min Q&amp;A</div></div>
  <div class="pg-fact"><div class="k"><i class="far fa-image"></i>Posters</div><div class="v">Room 1003</div><div class="s">Spots 43 to 66</div></div>
  <div class="pg-fact"><div class="k"><i class="far fa-clock"></i>Poster setup</div><div class="v">Morning</div><div class="s">Remove by 18:00</div></div>
</div>

<div class="pg-row pg-break"><div class="pg-time">09:00</div><div class="pg-body"><div class="pg-title" style="color:var(--ink);font-weight:600;font-size:17px;">Opening remarks</div></div></div>

<div class="pg-row pg-keynote"><div class="pg-time">09:10<small>40 min</small></div><div class="pg-body"><div class="pg-card"><span class="pg-tag">Keynote 1</span><div class="pg-title">Angela Yao</div></div></div></div>

<div class="pg-row pg-keynote"><div class="pg-time">09:50<small>40 min</small></div><div class="pg-body"><div class="pg-card"><span class="pg-tag">Keynote 2</span><div class="pg-title">Ming-Hsuan Yang</div></div></div></div>

<div class="pg-row pg-break"><div class="pg-time">10:30</div><div class="pg-body"><div class="pg-title"><i class="fas fa-coffee"></i>&nbsp; Coffee break</div></div></div>

<div class="pg-row pg-session"><div class="pg-time">10:45<small>to 11:35</small></div><div class="pg-body"><div class="pg-card session">
  <header><span class="pg-tag">Oral session 1</span><h3>Vision-Language &amp; Recognition</h3></header>
  <div class="pg-talk"><span class="t">10:45</span><span class="n">Teaching Vision-Language Models to Validate Technical Drawings and CAD Models</span><span class="pg-spot">Poster 43</span></div>
  <div class="pg-talk"><span class="t">10:55</span><span class="n">KhmerEduDoc: A Multimodal Document OCR Dataset for Low-Resource Khmer in the Wild</span><span class="pg-spot">Poster 44</span></div>
  <div class="pg-talk"><span class="t">11:05</span><span class="n">Changing the Script Is Not Recovering the Answer: Donor-Content Controls for Multilingual OCR-VQA</span><span class="pg-spot">Poster 45</span></div>
  <div class="pg-talk"><span class="t">11:15</span><span class="n">Evaluating Hyperparameter Robustness of Backbone and Pretraining Strategies in Fine-Grained Image Recognition</span><span class="pg-spot">Poster 46</span></div>
  <div class="pg-talk sponsor"><span class="t">11:25</span><span class="n">Sponsor talk: KC ML2</span><span></span></div>
</div></div></div>

<div class="pg-row pg-keynote"><div class="pg-time">11:35<small>40 min</small></div><div class="pg-body"><div class="pg-card"><span class="pg-tag">Keynote 3</span><div class="pg-title">Vu N. Duong <span class="pg-sub">(online)</span></div></div></div></div>

<div class="pg-row pg-break"><div class="pg-time">12:15</div><div class="pg-body"><div class="pg-title"><i class="fas fa-utensils"></i>&nbsp; Lunch break</div></div></div>

<div class="pg-row pg-session"><div class="pg-time">13:30<small>to 14:30</small></div><div class="pg-body"><div class="pg-card session">
  <header><span class="pg-tag">Oral session 2</span><h3>VLMs &amp; Driving Scenes</h3></header>
  <div class="pg-talk"><span class="t">13:30</span><span class="n">Beyond Calibration: A Trajectory-Level Evaluation of Verbalized Confidence in Vision-Language Models</span><span class="pg-spot">Poster 47</span></div>
  <div class="pg-talk"><span class="t">13:40</span><span class="n">Front-to-Back: Benchmarking Vision-Language Models for Asymmetric Cross-View Vehicle Re-Identification</span><span class="pg-spot">Poster 49</span></div>
  <div class="pg-talk"><span class="t">13:50</span><span class="n">Balancing Fairness and Utility in CLIP with Query-Adaptive Rewards</span><span class="pg-spot">Poster 55</span></div>
  <div class="pg-talk"><span class="t">14:00</span><span class="n">Quo Vadis, Driving Scene Reconstruction? Occlusion-Aware Gaussian Densification</span><span class="pg-spot">Poster 50</span></div>
  <div class="pg-talk"><span class="t">14:10</span><span class="n">Selecting Complementary Visual Evidence for Zero-Shot 3D Question Answering</span><span class="pg-spot">Poster 57</span></div>
  <div class="pg-talk"><span class="t">14:20</span><span class="n">PG-D2N: Darkening and Light-Source Decomposition for Low-Resource Day-to-Night Synthesis</span><span class="pg-spot">Poster 51</span></div>
</div></div></div>

<div class="pg-row pg-break"><div class="pg-time">14:30</div><div class="pg-body"><div class="pg-title"><i class="fas fa-coffee"></i>&nbsp; Coffee break</div></div></div>

<div class="pg-row pg-session"><div class="pg-time">14:45<small>to 15:35</small></div><div class="pg-body"><div class="pg-card session">
  <header><span class="pg-tag">Oral session 3</span><h3>Multimodal Sensing &amp; Human Activity</h3></header>
  <div class="pg-talk"><span class="t">14:45</span><span class="n">Shared Decoder Updates for Compute-Constrained Vision-Language Inference</span><span class="pg-spot">Poster 48</span></div>
  <div class="pg-talk"><span class="t">14:55</span><span class="n">What Can One Depth Sensor Tell About a Truckload? Sampling, Noise and Occlusion in a Synthetic Testbed</span><span class="pg-spot">Poster 52</span></div>
  <div class="pg-talk"><span class="t">15:05</span><span class="n">Evidence-Guided Attention Steering for Audio-Visual Hallucination Mitigation</span><span class="pg-spot">Poster 56</span></div>
  <div class="pg-talk"><span class="t">15:15</span><span class="n">Localization Is Not Enough: Image Fidelity under Progressive Aperture Thinning in Wideband Through-Wall RF Imaging</span><span class="pg-spot">Poster 53</span></div>
  <div class="pg-talk"><span class="t">15:25</span><span class="n">MyoMechanix: Biomechanically-Grounded Compositional Skilled Activity Understanding and Coaching</span><span class="pg-spot">Poster 54</span></div>
</div></div></div>

<div class="pg-row pg-highlight"><div class="pg-time">15:35</div><div class="pg-body"><div class="pg-title"><i class="fas fa-trophy"></i>&nbsp; Best Presenter Award, closing remarks &amp; group photo <a href="https://photos.app.goo.gl/vBxBp1v8qwoREy8j6" target="_blank" rel="noopener" style="font-size:14px;font-weight:400;margin-left:6px;"><i class="fas fa-camera"></i> Photos</a></div></div></div>

<div class="pg-row pg-keynote"><div class="pg-time">15:50<small>to 17:30</small></div><div class="pg-body"><div class="pg-card"><span class="pg-tag">Room 1003</span><div class="pg-title">Poster session &amp; networking</div><div class="pg-sub">Papers presented remotely have their videos on this website</div></div></div></div>

</div>

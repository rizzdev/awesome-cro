# Awesome CRO [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> The conversion rate optimization stack, tools and learning, in one place.

Most CRO lists are a vendor's own comparison page dressed up as a resource, or something nobody has touched since half the links went stale after an acquisition. I run experimentation for a living, so I kept my own.

Full-stack experimentation platforms, heatmaps and session replay, landing page and personalization tools, the self-hosted and open source options for when you don't want a vendor holding your test data, and the papers, books and communities that actually taught me something about running a test properly. Something only makes the cut if I'd genuinely reach for it or point a teammate to it.

🌿 means it's newer and still under 500 stars. Often worth a try, just less proven than the ones that have been around a while.

## Contents

<table>
<tr>
<td valign="top">

- [🧪 A/B Testing &amp; Experimentation Platforms](#ab-testing-experimentation-platforms)
- [🐙 Open Source Feature Flags &amp; Experimentation](#open-source-feature-flags-experimentation)
- [🎰 Multi-Armed Bandit &amp; Stats Libraries](#multi-armed-bandit-stats-libraries)
- [📊 Analytics, Heatmaps &amp; Session Replay](#analytics-heatmaps-session-replay)

</td>
<td valign="top">

- [🖼️ Landing Page &amp; Website Builders](#landing-page-website-builders)
- [🎯 Personalization](#personalization)
- [📝 Surveys &amp; Feedback](#surveys-feedback)
- [📥 Lead Capture &amp; Popups](#lead-capture-popups)

</td>
<td valign="top">

- [🔌 Platform-Specific Plugins](#platform-specific-plugins)
- [📚 Learning &amp; Research](#learning-research)
- [📈 Statistics, Papers &amp; Books](#statistics-papers-books)
- [🎙️ Communities &amp; Podcasts](#communities-podcasts)

</td>
</tr>
</table>

---

<a id="ab-testing-experimentation-platforms"></a>
## 🧪 A/B Testing & Experimentation Platforms

- **[Optimizely](https://www.optimizely.com)** · Enterprise experimentation and feature management platform, one of the original A/B testing pioneers
- **[VWO](https://vwo.com)** · Full-stack conversion optimization platform combining A/B testing, behavioral analytics and personalization
- **[AB Tasty](https://www.abtasty.com)** · European digital experience optimization platform for experimentation, personalization and feature management
- **[Convert](https://www.convert.com)** · Privacy-focused A/B testing platform for mid-market and enterprise teams with transparent pricing
- **[Kameleoon](https://www.kameleoon.com)** · AI-powered experimentation and personalization platform for marketing and product teams
- **[Eppo](https://www.geteppo.com)** · Warehouse-native experimentation and feature flagging platform, folding into Datadog Experiments after the acquisition
- **[Split](https://www.split.io)** · Feature flagging and experimentation platform built for developer workflows, now part of Harness
- **[Statsig](https://www.statsig.com)** · Experimentation platform bundling feature flags, A/B testing, product analytics and session replay
- **[Amplitude Experiment](https://amplitude.com/experiment)** · Feature flagging and A/B testing tied directly to Amplitude's behavioral analytics
- **[LaunchDarkly](https://launchdarkly.com)** · Feature management platform combining flagging, experimentation and release observability
- **[ConfigCat](https://configcat.com)** 🌿 · Developer-friendly feature flag service with a generous free tier
- **[Webtrends Optimize](https://www.webtrends-optimize.com)** 🌿 · Web experimentation and personalization platform positioned as a VWO alternative
- **[UXtweak](https://www.uxtweak.com)** 🌿 · All-in-one user research and testing platform bundling usability testing with CRO tools
- **[Coframe](https://www.coframe.com)** 🌿 · AI platform that generates and continuously tests website variations to lift conversion without extra engineering work
- **[Humblytics](https://humblytics.com)** 🌿 · Cookie-free A/B testing, heatmaps and Stripe-verified revenue attribution built for agencies and indie teams
- **[HeatMapX](https://heatmapx.com)** 🌿 · Developer-first heatmaps, A/B testing and on-site messaging with a Claude Code CLI for AI-driven fix patches
- **[Hell Yeah AI (Deja Vu)](https://www.hellyeahai.com)** 🌿 · AI-native experimentation tool that generates and ships test variants automatically

<a id="open-source-feature-flags-experimentation"></a>
## 🐙 Open Source Feature Flags & Experimentation

- **[GrowthBook](https://www.growthbook.io)** · Open source feature flagging and warehouse-native experimentation platform (MIT)
- **[Unleash](https://www.getunleash.io)** · Open source feature flag platform with enterprise governance and self-hosting options (Apache 2.0), 10k+ GitHub stars
- **[Flagsmith](https://www.flagsmith.com)** · Open source feature flag and remote config platform with real-time updates (MIT)
- **[PostHog](https://posthog.com)** · Open source all-in-one product analytics, feature flags, A/B testing and session replay platform
- **[OpenFeature + flagd](https://openfeature.dev)** · CNCF vendor-neutral feature flagging standard, with flagd as its reference self-hosted flag daemon, so you're never locked to one experimentation backend
- **[Flaggio](https://github.com/uw-labs/flaggio)** 🌿 · Self-hosted feature flag and A/B testing application with segments and percentage rollouts
- **[SwitchFeat](https://github.com/switchfeat-com/switchfeat)** 🌿 · Open source, self-hosted feature flags and A/B testing framework built in Node.js, TypeScript and React
- **[Bucketeer](https://github.com/bucketeer-io/bucketeer)** 🌿 · Self-hosted feature flag management and Bayesian A/B testing platform built by CyberAgent, supports progressive rollouts and OpenFeature
- **[FeatBit](https://www.featbit.co)** 🌿 · Open source feature flag and A/B testing platform with self-hosted and cloud options
- **[Flipt](https://www.flipt.io)** 🌿 · Open source feature flag platform that stores flags in Git, no database required
- **[Facet](https://github.com/writerslogic/facet)** 🌿 · Self-hosted, cookieless web analytics and A/B experimentation platform that deploys to Cloudflare Workers with one command
- **[PlanOut](https://github.com/facebookarchive/planout)** · Facebook's archived library and DSL for designing online field experiments, no longer maintained but still referenced in academic and engineering writeups, ported to Java, JS, Julia and Ruby
- **[Wasabi](https://github.com/intuit/wasabi)** · Intuit's open source enterprise A/B testing REST API platform, explicitly unmaintained per its own README but still usable and self-hostable

<a id="multi-armed-bandit-stats-libraries"></a>
## 🎰 Multi-Armed Bandit & Stats Libraries

- **[slots](https://github.com/roycoding/slots)** 🌿 · Lightweight Python multi-armed bandit library (epsilon-greedy, softmax, UCB1, Bayesian bandit)
- **[PyBandits](https://github.com/PlaytikaOSS/pybandits)** 🌿 · Python library for stochastic and contextual multi-armed bandits using Thompson Sampling
- **[SMPyBandits](https://smpybandits.github.io)** 🌿 · Research-grade Python library with 65+ single- and multi-player bandit algorithms for experimentation research
- **[StreamingBandit](https://github.com/nth-iteration-labs/streamingbandit)** 🌿 · Self-hosted webserver for running and evaluating contextual multi-armed bandit experiments

<a id="analytics-heatmaps-session-replay"></a>
## 📊 Analytics, Heatmaps & Session Replay

- **[Hotjar](https://www.hotjar.com)** · Heatmaps, session recordings and on-site surveys for understanding user behavior, now part of Contentsquare
- **[Microsoft Clarity](https://clarity.microsoft.com)** · Free heatmap and session recording tool from Microsoft with unlimited usage
- **[FullStory](https://www.fullstory.com)** · Digital experience analytics platform with session replay and behavioral data for product and UX teams
- **[Mouseflow](https://mouseflow.com)** · Session replay, heatmaps and form analytics with field-level drop-off tracking
- **[Contentsquare](https://contentsquare.com)** · Enterprise digital experience analytics platform combining heatmaps, session replay and journey analysis
- **[LogRocket](https://logrocket.com)** · Session replay and frontend monitoring popular with engineering and product teams
- **[Smartlook](https://www.smartlook.com)** · Session recordings, heatmaps and event tracking for websites and mobile apps
- **[Crazy Egg](https://www.crazyegg.com)** · One of the original heatmap and A/B testing tools, tracking scroll, click and confetti reports since 2005
- **[Plerdy](https://www.plerdy.com)** 🌿 · Heatmaps, session replay, conversion funnels and SEO audit tools in one suite
- **[Matomo](https://matomo.org)** · Open source, privacy-focused web analytics platform with heatmaps and session recordings as add-ons
- **[Glassbox](https://www.glassbox.com)** · Enterprise digital experience analytics with session replay and automatic PII masking
- **[Quantum Metric](https://www.quantummetric.com)** · Enterprise continuous product design platform with session replay and journey analytics
- **[UXCam](https://uxcam.com)** 🌿 · Mobile-first session replay and analytics for iOS and Android apps
- **[Lucky Orange](https://www.luckyorange.com)** · Heatmaps, session recordings, surveys and live chat in one dashboard
- **[GeoTrack](https://geoverity.com/geotrack.html)** 🌿 · Session recordings, dynamic heatmaps and AI-driven visitor insights, plus A/B testing and Slack/email event alerts
- **[OpenReplay](https://github.com/openreplay/openreplay)** · Self-hosted session replay and product analytics suite, an open source alternative to FullStory/LogRocket with 12k+ GitHub stars
- **[WireQuery](https://github.com/WireQuery/wirequery)** 🌿 · Full-stack session replay paired with backend API/network call exploration, includes its own query language and built-in PII masking
- **[NotJar](https://not-jar.vercel.app)** 🌿 · Self-hosted, privacy-conscious heatmap and session-tracking alternative to Hotjar, very early stage
- **[Heatmap (ploi/heatmap)](https://github.com/ploi/heatmap)** 🌿 · Open source Laravel/Filament click and movement heatmap tracker, flagged not-yet-production-ready by its own maintainers but genuinely usable
- **[Temps](https://temps.sh)** 🌿 · Self-hosted session replay bundled with analytics and error tracking in a single Rust binary

<a id="landing-page-website-builders"></a>
## 🖼️ Landing Page & Website Builders

- **[Unbounce](https://unbounce.com)** · Landing page builder with AI copywriting and Smart Traffic auto-optimization
- **[Instapage](https://instapage.com)** · Enterprise landing page platform with 1:1 ad-to-page personalization and built-in heatmaps
- **[Leadpages](https://www.leadpages.com)** · Beginner-friendly landing page and lead generation builder with a broad template library
- **[Webflow](https://webflow.com)** · Visual web design platform for building fully custom, production-grade landing pages and sites
- **[Carrd](https://carrd.co)** · Simple, affordable builder for one-page sites and landing pages with a generous free tier
- **[Builder.io](https://www.builder.io)** · Visual headless CMS and page builder with built-in experimentation and personalization for teams shipping on Next.js/React
- **[Webstudio](https://github.com/webstudio-is/webstudio)** 🌿 · Open source visual website builder and Webflow alternative that connects to any headless CMS, self-hostable
- **[GrapesJS](https://github.com/GrapesJS/grapesjs)** · Open source drag-and-drop web builder framework for embedding a page/template editor into your own product, ~20k GitHub stars
- **[Silex](https://www.silex.me)** 🌿 · Free, open source no-code website builder positioned as a Webflow alternative with full design freedom
- **[InstantLand](https://github.com/Cybrarist/InstantLand)** 🌿 · Open source landing page and campaign builder with a GrapesJS visual editor, A/B testing and form/CRM integrations, can also clone existing site code into the editor

<a id="personalization"></a>
## 🎯 Personalization

- **[Dynamic Yield](https://www.dynamicyield.com)** · Mastercard-owned personalization platform for web, app and email experiences at enterprise scale
- **[Mutiny](https://www.mutinyhq.com)** · AI-driven B2B website personalization platform that customizes copy and CTAs by visitor profile
- **[Webflow Optimize](https://webflow.com/optimize)** 🌿 · AI-driven landing page personalization, formerly Intellimize, now built directly into Webflow
- **[Insider](https://useinsider.com)** · Omnichannel customer experience and personalization platform used as a Dynamic Yield alternative
- **[abmatic.ai](https://abmatic.ai)** 🌿 · AI-powered ABM website personalization tool positioned as a Mutiny alternative
- **[IntentFlow](https://github.com/yatrinn/intentflow)** 🌿 · Plug-and-play AI widget that detects visitor intent and injects personalized hero-section variants in real time
- **[Apache Unomi](https://unomi.apache.org)** · Apache Software Foundation open source customer data platform for real-time profiles and rule-based personalization, reference implementation of the OASIS Context Server standard

<a id="surveys-feedback"></a>
## 📝 Surveys & Feedback

- **[Typeform](https://www.typeform.com)** · Conversational, one-question-at-a-time form and survey builder
- **[Qualaroo](https://qualaroo.com)** · Non-intrusive contextual "Nudge" surveys for on-site and in-app user research
- **[Sprig](https://sprig.com)** · In-product surveys linked to session replay clips for correlating feedback with behavior
- **[Survicate](https://survicate.com)** · On-site and in-product survey platform for continuous customer feedback collection
- **[Refiner](https://refiner.io)** 🌿 · In-app microsurvey tool built specifically for SaaS products with deep usage-based targeting
- **[Formbricks](https://github.com/formbricks/formbricks)** · Open source, self-hosted survey and in-app feedback platform (AGPLv3), unlimited responses when self-hosted, an alternative to Typeform/Qualtrics/Sprig
- **[Mopinion](https://mopinion.com)** 🌿 · Feedback analytics platform for web, mobile and email surveys
- **[SurveyMonkey](https://www.surveymonkey.com)** · Widely used standalone survey builder for market research and CSAT/NPS
- **[Pendo](https://www.pendo.io)** · Product experience platform combining in-app surveys, NPS and feature analytics
- **[OpenSurvey](https://github.com/mohitbadwal/opensurvey)** 🌿 · Self-hosted survey and experience-data platform with a visual builder, conditional logic and funnel drop-off analytics (MIT)
- **[Volet](https://github.com/mydnic/volet)** 🌿 · Extensible, embeddable customer feedback widget for Laravel applications
- **[TinyFeedback](https://github.com/sambassari/TinyFeedback)** 🌿 · One-script open source feedback widget you can drop into any website
- **[Satismeter NPS Widget](https://github.com/satismeter/nps-widget)** 🌿 · Embeddable Net Promoter Score survey widget from the Satismeter customer feedback platform

<a id="lead-capture-popups"></a>
## 📥 Lead Capture & Popups

- **[OptinMonster](https://optinmonster.com)** · Popup and lead generation builder powering over a million websites, especially on WordPress
- **[Sleeknote](https://sleeknote.com)** 🌿 · On-site popup and lead generation campaigns for ecommerce brands
- **[Privy](https://www.privy.com)** · Popup, email and SMS lead capture platform built primarily for Shopify and ecommerce brands
- **[Wisepops](https://wisepops.com)** 🌿 · On-site popup and personalization builder positioned as an OptinMonster alternative
- **[OptiMonk](https://www.optimonk.com)** · Popup, exit-intent and on-site personalization tool for ecommerce
- **[Poptin](https://www.poptin.com)** 🌿 · Popup and lead form builder with a generous free plan
- **[Convertful](https://convertful.com)** 🌿 · Opt-in form and popup builder with quiz and gamification widgets
- **[SuperPopups](https://www.superpopups.com)** 🌿 · Lightweight popup and exit-intent builder aimed at small sites

<a id="platform-specific-plugins"></a>
## 🔌 Platform-Specific Plugins

- **[Nelio A/B Testing](https://wordpress.org/plugins/nelio-ab-testing/)** 🌿 · Native WordPress plugin for A/B testing, heatmaps and conversion optimization without external tools
- **[AB Split Test](https://absplittest.com)** 🌿 · WordPress plugin for split testing blocks, pages, shortcodes and custom code entirely inside your own install
- **[Split Test for Elementor](https://splittestforelementor.com)** 🌿 · A/B testing plugin for Elementor that tests individual widgets or whole pages against each other
- **[PageFly](https://pagefly.io)** · Shopify landing/product page builder with built-in A/B testing and heatmap preview
- **[Shoplift](https://www.shoplift.app)** 🌿 · Shopify-native A/B testing app for product pages and checkout flows
- **[ConvertFlow](https://www.convertflow.com)** · Funnel and landing page builder with personalization and A/B testing for Shopify and general web

<a id="learning-research"></a>
## 📚 Learning & Research

- **[CXL](https://cxl.com)** · Conversion optimization training, agency and research institute widely cited across the CRO industry
- **[Baymard Institute](https://baymard.com)** · UX research institute benchmarking ecommerce sites against hundreds of usability guidelines
- **[Nielsen Norman Group](https://www.nngroup.com)** · Longstanding UX research organization publishing usability and conversion-relevant studies for two decades
- **[GoodUI](https://goodui.org)** · Evidence-based UX and conversion pattern library built from ongoing A/B test research
- **[Growth.Design](https://growth.design)** · Comic-style case studies breaking down growth and UX psychology behind product decisions
- **[Copyhackers](https://copyhackers.com)** · Conversion-focused copywriting blog and training, a CXL-adjacent staple for CRO writers
- **[Reforge](https://www.reforge.com)** · Practitioner-led growth and product marketing courses, the closest training alternative to CXL
- **[GrowthHackers](https://growthhackers.com)** · Long-running growth marketing community with an experiments and case-study library
- **[Mobbin](https://mobbin.com)** · Searchable library of real app and web UI screens for conversion-pattern reference
- **[PageFlows](https://pageflows.com)** 🌿 · Library of recorded user flows through real products for UX and conversion research
- **[Landingfolio](https://www.landingfolio.com)** 🌿 · Curated, searchable gallery of landing page designs and components
- **[Shopify CRO, AOV & Retention Checklist](https://github.com/100xretention/shopify-cro-checklist)** 🌿 · Open checklist for auditing a Shopify store's measurement, speed, product pages, cart, checkout, AOV and retention before building a test backlog

<a id="statistics-papers-books"></a>
## 📈 Statistics, Papers & Books

- **[Evan Miller's A/B Testing Tools](https://www.evanmiller.org/ab-testing/)** · Widely-cited free calculators for sample size, t-test, chi-squared, Poisson and survival analysis in A/B tests
- **[ExP Platform (Ron Kohavi)](https://exp-platform.com)** · Ron Kohavi's hub of peer-reviewed experimentation papers, courses and rules of thumb from Microsoft/Airbnb-scale testing
- **[Trustworthy Online Controlled Experiments](https://experimentguide.com)** · Kohavi, Tang and Xu's practical guide to A/B testing at scale, considered the field's definitive text
- **[Statistical Methods in Online A/B Testing](https://www.abtestingstats.com)** 🌿 · Georgi Georgiev's book on the statistics of continuous monitoring, sequential testing and risk management in A/B tests
- **[Peeking at A/B Tests](https://arxiv.org/abs/1512.04922)** · Optimizely's KDD 2017 paper on always-valid inference for continuously-monitored A/B tests, foundational for sequential testing
- **[YEAST: Yet Another Sequential Test](https://arxiv.org/pdf/2406.16523)** 🌿 · 2024 paper proposing a new sequential testing method for online experimentation
- **[A/B Testing: A Systematic Literature Review](https://arxiv.org/pdf/2308.04929)** 🌿 · 2023 survey paper mapping the academic literature on A/B testing methodology and practice

<a id="communities-podcasts"></a>
## 🎙️ Communities & Podcasts

- **[Experiment Nation](https://www.experimentnation.com)** · Community, podcast, newsletter and Slack for CRO and experimentation practitioners founded by Rommil Santiago, also publishes the book Prove It or Lose It
- **[CRO.CAFE](https://www.cro.cafe)** · Long-running multilingual podcast on conversion optimization hosted by CRO specialist Guido X Jansen
- **[MeasureCamp](https://measurecamp.org)** · Free community-run unconference series for digital analytics and CRO practitioners, held in 27+ cities
- **[Speero](https://speero.com)** · Experimentation agency publishing XOS frameworks, benchmark reports, a newsletter and the EXL conference for CRO teams
- **[r/CRO](https://www.reddit.com/r/CRO/)** 🌿 · Reddit community for practitioner discussion on conversion rate optimization

---

*Last audited 2026-07-22 · 122 items · [Submit an entry](contributing.md)*

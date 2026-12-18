<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Adamu Abubakar, speech and language research" src="assets/banner-light.svg" width="100%">
</picture>

## Speech AI and research engineering

I build speech systems for African languages, with a focus on Hausa and low-resource NLP. I earned my PhD at the University of Alabama in December 2026, where my research connects computational phonetics, speech synthesis, and digital humanities. I bring a linguist's and literary scholar's ear to AI: tone, orthography and the voices of the communities whose languages these systems serve.

**Open to roles in speech AI, applied ML, and research engineering.**

[Portfolio](https://adamu.tech/) · [CV](https://adamu.tech/cv) · [Hugging Face](https://huggingface.co/adab-tech) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=08cPiU8AAAAJ) · [LinkedIn](https://www.linkedin.com/in/adamudanjuma/) · [Contact](mailto:contact@adamu.tech)

## Selected work

### [Murya](https://github.com/adab-tech/hausa-ai)

I built an eight-voice Hausa text-to-speech system and packaged the WAXAL–Piper models for CPU inference with ONNX. The training work covers Hausa graphemes, tone and vowel-length normalization, and forced alignment to recover usable speech segments. The app runs on FastAPI and React.

[Try Murya](https://app.murya.ng/) · [Model and voice samples](https://huggingface.co/adab-tech/murya-piper-hausa-tts) · [Technical report](https://github.com/adab-tech/hausa-ai/blob/main/docs/waxal_piper_technical_report.md)

### [Robinson Hausa–English Lexicon](https://huggingface.co/datasets/adab-tech/murya-hausa-en-lexicon-robinson1914)

A structured, searchable dataset from the 1914 Hausa–English dictionary. I parsed and curated historical entries for reuse in Hausa lexical research and language technology.

### [Mapping Voices](https://github.com/adab-tech/mapping)

An interactive atlas for discovering oral-history and voice-testimony collections. The atlas pairs a Leaflet map with openly licensed metadata, documented classification, and links to the institutions that hold the recordings.

[Browse the atlas](https://adamu.tech/mapping/) · [Cite the dataset](https://doi.org/10.5281/zenodo.22996478)

### [Global Opportunities](https://github.com/adab-tech/globalopportunities)

A searchable index of scholarships, fellowships, grants, and jobs. I built the scheduled ingestion, moderation workflow, and FastAPI/PostgreSQL backend, with Cloudflare Workers serving the public frontend.

[Browse opportunities](https://globalopportunities.app/)

### [Bama Pick Me](https://github.com/adab-tech/bama-pickme)

A free donation and request board for University of Alabama students. Donors post items, seekers post what they need, and claiming an item opens a private chat to arrange the pickup. Handoffs happen at public campus safe zones, other pickup pins are blurred until a handoff is set, and an automatic check flags listings that ask for payment or outside links. Built with Kotlin, Jetpack Compose and Firebase; Android and iOS apps are in development.

[Try the demo](https://bama-pick-me-demo.adab-tech.chatgpt.site/)

### [Constellation](https://github.com/adab-tech/rare-disease-atlas-41a921d6)

A rare-disease knowledge graph prototype built at the 7th Global AI Hackathon. It explores links between conditions, genes, and phenotypes through an interactive D3 graph, with symptom-term matching that runs in the browser.

[Explore the prototype](https://rare-disease-atlas.lovable.app/)

## More production work

- [Imodoye](https://github.com/adab-tech/imodoye-web) supports a writers’ residency and literary review with applications, cohort pages, and editorial tools. [Live site](https://imodoye.ng/)
- [Adab Real Estate](https://github.com/adab-tech/adab-real-estate-web) is a Next.js and Supabase listings site with a property administration dashboard. [Live site](https://adab.ng/)

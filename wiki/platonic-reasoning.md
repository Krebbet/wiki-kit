# Platonic Reasoning: text-only alignment to a frozen encoder

arXiv:2611.41696 (Balestriero, LeCun). Lets a text LLM reason about a frozen non-text encoder's modality (physics simulations, EEG, images) by aligning the encoder to a text-only "Platonic JEPA" with one linear map fitted on about 10 pairs. No network is trained on paired data. The authors report it beats LoRA-fine-tuned open VLMs on blind open questions about simulations, and that a 109M text JEPA reaches higher alignment with DINOv2-g than 30 LMs up to 284B (mutual 10-NN .188 vs best .169). Numbers are self-reported; reasoning results are LLM-judged.

## Method
- Ingredients: a frozen anchor encoder (DINOv2 ViT-B for images, text-free SSL encoders elsewhere), an unpaired target-modality text corpus, a generalist LM, and a few pairs.
- Theory: Thm 1 (the anchor caps the alignment any text encoder can reach); Thm 2 (every anchor has Platonic views whose JEPA reaches the cap); Thm 3 (alignment is maximal exactly at Platonic views; one linear map suffices, a rotation only if the anchor has no nuisance, else ridge); Prop 1 (imagining yields good views).
- Platonic View Search (PVS): Qwen2.5-7B-Instruct rewrites each corpus text under one of 5 generic prompts (imagine, paraphrase, literal, report, caption). A small BERT-S [[lejepa]] is trained per candidate and scored by held-out rotation-fit R@1 on a few hundred validation pairs. The best generator rewrites the full corpus and the Platonic JEPA (BERT-B 109M / BERT-L 335M) trains on those views.
- Readout: one map (rotation / ridge / anchored alignment) from anchor to JEPA, then either a text-only-trained decoder LM reading 10 soft-prompt tokens (cf. [[latentpress]]) or an in-context reader (gpt-oss-120b) given the top-5 retrieved corpus texts.

## Results
- Flickr30k R@1: imagined views .309 vs human co-caption oracle .246. With the stable recipe, .272/.279 vs .245 oracle vs .138 bad views. Holds across DINOv2/v3, I-JEPA and MAE anchors, and on STS-B (.640 vs .584) and COCO-5k.
- Wikipedia, 1M sentences: bad views .066 to imagine-a-photograph .164 (2.5x).
- Scale: 109M JEPA on 10M Wikipedia sentences with 2 imagined views each reaches WIT-1024 mutual 10-NN of .188 with DINOv2-g. All 30 LMs (0.5B-284B) score lower, best Qwen2.5-72B at .169. This closes ~2/3 of the gap to an oracle trained on recaptions of 940M images. This is a mutual-kNN alignment metric, not task capability. Contrastive encoders trained on ~1B human pairs overtake once the map is fit on hundreds of pairs.
- Unpaired captioning: COCO Karpathy CIDEr 66.4 (map fit on Flickr30k) vs Feng et al. unpaired 54.9; 93.0 with COCO pairs.
- 14 domains: PVS gain over bad views ranges from 4% (wrist motion) to 65% (photographs).
- Open questions: with a 10-pair map it beats Qwen3.8-27B and Gemma-4-31B LoRA-tuned on the same pairs on blind questions about The Well simulations, and narrowly on EEG labels. Per-sample scores (e.g. 10/10 vs VLM 0/10) are LLM-judged, as the authors acknowledge.

## Applicability and caveats
- Fits domains with a strong text-free SSL encoder, abundant unpaired domain text and 10-300 pairs: scientific simulation, EEG, wearables, bioacoustics, proteins, satellite imagery.
- Needs at least ~10 pairs for the map; zero-pair R@1 is at most .017 on COCO and <=.003 elsewhere.
- Stated limitations (Appendix H): views inherit anchor invariances (weak on chest X-ray); imagined views follow the LM's stereotyped prior; caption metrics reward templates (a fixed report beats every method on IU X-ray); labels or logistic regression win from ~30 pairs on EEG and lung sounds; nearest-pair copying leads on simulations; open questions mostly test what the system implies, not input-specific reasoning; PVS mostly rejects bad views but is often within noise among generic prompts.
- The evaluation relies on an LLM judge, see [[jev-as-a-judge]].

## Reproducibility
Code (github.com/galilai-group/platonic-reasoning), an HF demo and models/data (HF galilai-group) are released. Single seed for the 10M Wikipedia JEPA, 3 seeds on Flickr30k, 3 pair draws (1 for Qwen3.8 on EEG). No independent reproduction seen.

## Source
- `raw/research/weekly-2026-12-05/02-platonic-reasoning.md` (capture title is a mis-extracted section header; summary built from the capture, not necessarily the full paper)
- https://arxiv.org/abs/2611.41696

## Related
- [[lejepa]] - direct dependency; its recipe and BERT variants train the Platonic JEPA.
- [[vision-banana]] - also links vision encoders to language outputs cheaply, via instruction tuning rather than text-only alignment.
- [[orca-world-foundation]] - frozen world-model backbone plus lightweight readouts.
- [[latentpress]] - frozen decoder reading a continuous embedding via soft tokens.
- [[jev-as-a-judge]] - LLM-judge caveat.
- [[self-play-pretraining-zero-data]] - learning signal built from synthetic views.

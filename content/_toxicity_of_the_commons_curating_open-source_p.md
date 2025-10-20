## Toxicity of the Commons: Curating Open-Source Pre-Training Data

**3.a.ii Focal Points > AI and ‘open’ > Open data**
3.a.iii (open source); 3.c.v.3 (accountability-related)
#curation; #toxicity filtering; #classifiers; #safety; #public domain

Ishita:

Arnett, Catherine, Eliot Jones, Ivan P. Yamshchikov, and Pierre-Carl Langlais. 2024. “Toxicity of the Commons: Curating Open-Source Pre-Training Data.” arXiv:2410.22587. Preprint, arXiv, November 18. https://doi.org/10.48550/arXiv.2410.22587.

Arnett et al. propose a data curation pipeline to filter toxic content/output by AI models trained on public domain data. Aligning language models with datasets while preserving the original text data’s properties is challenging, especially with public domain data. It is not possible to filter out every toxic content, with enough training tokens remaining; therefore a different approach is needed. With that purpose, the authors created a customized training dataset called ‘Toxic Commons’, consisting of five different text dimensions, namely racial/ origin-based, gender/sex-based, religious, ability-based discrimination, and violence. Celadon, a custom classifier to detect harmful content, is trained using this dataset. Finally, a computer-and data-efficient filtering strategy was outlined that optimizes safety filtering in respect to the available filtered training data. This method effectively handles toxic content in the pre-training public data and has broad implications across the open AI community.
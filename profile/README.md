<p align="center">
  <img src="assets/icon.png" alt="CSIRT SLM Memorization" width="150">
</p>

<h1 align="center">CSIRT SLM Memorization</h1>

<p align="center">
  <b>Decomposing memorization reduction in privacy-preserving fine-tuning of small language models for CSIRTs.</b><br>
  Built at <a href="https://ai-horizon-labs.github.io/">AI Horizon Labs</a>.
</p>

CSIRTs increasingly fine-tune language models on vulnerability scans, yet such records expose internal topology and create privacy risk under GDPR and LGPD.

This is the first empirical study of how DP-SGD and HMAC pseudonymization compose when fine-tuning 1 to 3B small language models on structured CSIRT data, across 96 LoRA adapters over four models and four training regimes, with 20 planted canaries audited through four extraction attacks.

## What the study measured

| | |
|---|---|
| Memorization drop reproduced by cutting optimizer updates alone | 66 to 132% of the gap, 100% on average over 4 models and 3 seeds |
| What DP-SGD at epsilon 8 and 2 adds | the formal (epsilon, delta) guarantee, with no significant further reduction |
| Exposure of the original identifier after HMAC pseudonymization | down 40 to 61% |
| Exposure of the pseudonym itself | within 0.65 bits of the floor of about 1 bit, so no new target |
| F1-macro on severity classification | 0.19 to 0.28, far from the operational 0.5 |

The paper appeared at BRACIS 2026, in Lecture Notes in Computer Science (Springer), and is also on arXiv (2606.28479).

## The paper page

The project page has the findings as animated figures, the abstract, the links and the citation.

<p align="center">
  <a href="https://csirt-slm-memorization.github.io/">
    <img src="assets/page.png" alt="Project page of CSIRT SLM Memorization" width="720">
  </a>
</p>

## Repositories

<table>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CristhianKapelinski/csirt-slm-memorization"><img src="assets/icon.png" alt="csirt-slm-memorization" width="120"></a>
</td>
<td valign="middle">
<a href="https://github.com/CristhianKapelinski/csirt-slm-memorization"><b>csirt-slm-memorization</b></a><br>
The artifact of the paper, with the code and data behind its numbers. It stays at its original address because the published paper cites it.
</td>
</tr>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/csirt-slm-memorization/csirt-slm-memorization.github.io"><img src="assets/page.png" alt="csirt-slm-memorization.github.io" width="280"></a>
</td>
<td valign="middle">
<a href="https://github.com/csirt-slm-memorization/csirt-slm-memorization.github.io"><b>csirt-slm-memorization.github.io</b></a><br>
The source of the project page, in English, Portuguese and Spanish.
</td>
</tr>
</table>

## People

We work at [AI Horizon Labs](https://ai-horizon-labs.github.io/), a research group on
artificial intelligence and software engineering at the Universidade Federal do Pampa
(UNIPAMPA), on the Alegrete campus in Rio Grande do Sul, Brazil.

<table>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/CristhianKapelinski"><img src="https://github.com/CristhianKapelinski.png?size=200" width="120" alt="Cristhian Kapelinski"></a>
</td>
<td valign="top">
<b>CRISTHIAN KAPELINSKI</b> works on security, privacy, and machine learning at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA). He has held research fellowships with the Brazilian National Research and Education Network (RNP), where he led the AnonShield and AnonLFI pseudonymization frameworks, with the Instituto Tecnológico de Aeronáutica (ITA), and with the LARC laboratory of the University of São Paulo (USP). His interests include privacy and memorization in language models, their use in security operations and the attacks against them, and large-scale measurement of software ecosystems.
<br><br>
<a href="https://orcid.org/0009-0005-5750-022X">ORCID</a> ·
<a href="http://lattes.cnpq.br/0100277568164430">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=lV1lq-0AAAAJ">Scholar</a> ·
<a href="https://github.com/CristhianKapelinski">GitHub</a> ·
<a href="https://www.linkedin.com/in/cristhiankapelinski">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/diegokreutz"><img src="https://github.com/diegokreutz.png?size=200" width="120" alt="Diego Kreutz"></a>
</td>
<td valign="top">
<b>DIEGO KREUTZ</b> is a professor and researcher at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), where he has taught since 2008 and coordinates the group. He received the B.S. degree in computer science and the M.Sc. degrees in production engineering and in informatics from the Universidade Federal de Santa Maria (UFSM), and the Ph.D. degree in computing, and has carried out research at the University of Lisbon, the University of Luxembourg and Monash University. His interests include cybersecurity and adversarial AI, language models, AutoML, distributed systems and networks, and software artifact engineering.
<br><br>
<a href="https://orcid.org/0000-0003-0830-0238">ORCID</a> ·
<a href="http://lattes.cnpq.br/2781747995973774">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=JcL8biEAAAAJ">Scholar</a> ·
<a href="https://github.com/diegokreutz">GitHub</a> ·
<a href="https://www.linkedin.com/in/diegokreutz/">LinkedIn</a>
</td>
</tr>
</table>

Lattes is the Brazilian national registry of researcher CVs, maintained by CNPq, the federal
research council.

## Citing

```bibtex
@inproceedings{kapelinski2026decomposing,
  author        = {Kapelinski, Cristhian and Kreutz, Diego},
  title         = {Decomposing Memorization Reduction in Privacy-Preserving Fine-Tuning of {SLMs} for {CSIRTs}},
  booktitle     = {Intelligent Systems (BRACIS 2026)},
  series        = {Lecture Notes in Computer Science},
  pages         = {641--656},
  publisher     = {Springer},
  year          = {2026},
  doi           = {10.1007/978-3-032-39898-7_43},
  eprint        = {2606.28479},
  archivePrefix = {arXiv}
}
```

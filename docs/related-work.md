# Related proposals and legal context

The question AICL explores is whether a developer should be able to choose different forms of disclosure at successive training stages.

| Reference | What to compare |
| --- | --- |
| [CCAI, license appendix](https://arxiv.org/pdf/2507.12713#page=17) | For generative models, the appendix calls for source code, a meaningful training-data description, parameters, weights and architecture. AICL lets a stage release parameters with supporting materials or actual stage data with processing instructions. |
| [Fair AI Public License 1.0](https://scancode-licensedb.aboutcode.org/fair-ai-public-1.0.html) | Its definition of modification includes training a model. AICL follows later updates and gives each covered stage a release choice. |
| [inno³, AI model component exception](https://inno3.fr/en/blog/an-ai-model-component-exception-for-open-source-licenses/) | Examines model components integrated into software. AICL also addresses hosted deployment and internal commercial production. |

## Where the legal question starts

A copyright condition matters only where a party needs the offered permission. Control of software does not establish control of every model trained on it. The draft does not assume that every weight file attracts copyright.

[Directive (EU) 2019/790, Articles 3 and 4](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng) distinguishes the scientific research exception from the general mining exception subject to rights reservation. See the [technical note](../specifications/machine-readable.md).

The [Advocate General's opinion in C-250/25, Like Company, 3 November 2026](https://curia.europa.eu/site/upload/docs/application/pdf/2026-11/cp260155en.pdf) addresses language models and EU copyright. An Advocate General's opinion is advisory. It does not validate AICL.

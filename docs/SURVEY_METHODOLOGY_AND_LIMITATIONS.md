# Survey Methodology and Limitations

This note records the context needed to interpret the OSMI 2014 Mental Health in Tech Survey analysis responsibly. It supplements the project README; it does not replace the original survey documentation or the notebook's cleaning audit trail.

## Source and unit of analysis

- **Source:** Open Sourcing Mental Illness (OSMI), Mental Health in Tech Survey, 2014.
- **Unit:** one survey response. The README describes 1,259 responses and 27 questions; some headline calculations use 1,251 records after the documented age cleaning.
- **Design:** an online, voluntary, self-reported survey. The respondents are not a probability sample of all technology workers.
- **Scope:** the survey reflects the context and wording of 2014. It should not be presented as a current estimate of workforce mental-health prevalence.

## Population and representativeness

The README reports that the sample is 79% male and 60% American, with only seven countries having more than 20 responses. These imbalances limit comparisons across demographic and geographic groups. Small subgroup percentages can be unstable, and observed differences should not be generalised to all employees or organisations.

## Cleaning and denominator transparency

The project documents the following important decisions:

- Age values are restricted to 18–75; eight rows with implausible values are removed.
- Free-text gender responses are consolidated using reproducible rule-based categories.
- Blank `work_interfere` responses are represented as “Not applicable”, rather than dropped. The README explains that dropping them would materially inflate the treatment headline.
- The `comments` field is excluded because it is predominantly empty and is not analysed as free text.
- The state field is interpreted in the context of a question that applies only to US respondents.

When quoting a percentage, state its denominator and confirm whether it uses the raw response count or the cleaned analysis population. Do not mix counts from different stages of preprocessing.

## Association is not causation

The analysis is descriptive and observational. For example, the association between knowing available care options and having sought treatment does not establish that awareness caused treatment-seeking. People who have already sought care may be more likely to learn about available options; other factors may influence both awareness and treatment.

Similarly, correlations between work interference and treatment-seeking do not prove that one causes the other. Use language such as “associated with”, “observed among respondents”, or “in this survey sample”. Avoid causal claims such as “increases”, “reduces”, or “leads to” unless supported by a suitable causal design.

## Sensitive attributes and responsible communication

Mental-health experiences are personal and potentially sensitive. Report aggregate patterns, avoid attempting to identify individuals, and do not use demographic associations to stereotype or make employment decisions about people. The dashboard is an educational analytics project, not a clinical screening or diagnostic tool.

## Before presenting a finding

1. Identify the survey year and voluntary self-reported nature of the data.
2. State the cleaned population and denominator used for the statistic.
3. Check subgroup sizes before comparing rates.
4. Describe findings as associations, not causes.
5. Avoid presenting 2014 sample statistics as current workforce prevalence.
6. Do not use the analysis to diagnose, rank, or make decisions about individual employees.
7. Separate descriptive evidence from recommendations that would need prospective evaluation.

---

*Documentation-only supplement based on the repository README and its stated cleaning decisions. No survey records, notebook cells, dashboard code, or analytical outputs are changed.*
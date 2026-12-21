# Annotation Guidelines

These guidelines define how to label messages for the Arabic Students and Careers Assistant. Apply the same rules consistently across all dataset sources.

## 1. Intent annotation

Assign exactly one intent to each message.

| Intent | Use when the user is asking about | Example |
|---|---|---|
| `ask_major_info` | A university major, its content, or study field | شو تخصص هندسة البرمجيات؟ |
| `ask_university_info` | General information about a university | وين جامعة اليرموك؟ |
| `ask_admission_score` | Admission scores, averages, or admission thresholds | كم معدل القبول للطب؟ |
| `ask_tuition_fees` | Tuition, registration fees, or study costs | كم رسوم تخصص المحاسبة؟ |
| `ask_scholarship` | Scholarships or financial study support | في منح للطلاب؟ |
| `ask_study_plan` | Study plans, courses, or required subjects | شو مواد السنة الثانية؟ |
| `ask_internship` | Internship or training opportunities | وين بلاقي تدريب QA؟ |
| `ask_job_opportunities` | Available jobs or job openings | في وظائف Junior Developer؟ |
| `ask_job_requirements` | Qualifications, skills, or requirements for a job | شو المهارات المطلوبة لوظيفة QA؟ |
| `out_of_scope` | Requests unrelated to students, education, careers, jobs, or internships | كيف الطقس اليوم؟ |

If a message is ambiguous, use its main request to select the single best-fitting intent. Do not assign multiple intents because the current project schema supports one intent per message.

## 2. Slot annotation

Extract only information explicitly stated in the message. Do not infer missing values from context or general knowledge.

| Slot | What to extract | Example value |
|---|---|---|
| `major_name` | Name of a university major or field of study | هندسة البرمجيات |
| `university_name` | Name of a university or educational institution | الجامعة الأردنية |
| `city` | City or place explicitly mentioned | عمان |
| `job_title` | Job or professional title | QA Engineer |
| `degree_level` | Degree level | بكالوريوس |
| `date` | Explicit temporal expression indicating when an event, internship, or study activity takes place or is requested. Includes months, seasons, academic terms, and relative time expressions. | شهر 9، الصيف، صيفي، الفصل الصيفي |
| `skill` | Skill, technical competency, interpersonal skill, or professional certification explicitly mentioned. | SQL، Python، التواصل، PMP، CCNA |

A message may contain zero, one, or several slots. If a slot is not mentioned, do not create it.

## 3. BIO tagging

Use BIO tags for token-level slot labels:

- `B-slot`: first token of a slot value.
- `I-slot`: remaining token(s) in the same slot value.
- `O`: token that does not belong to a slot.

Example:

| Token | Tag |
|---|---|
| بدي | O |
| أدرس | O |
| هندسة | B-major_name |
| البرمجيات | I-major_name |

For the agreed Arabic-prefix convention, keep the prefix attached to the written word and include it in the tagged span. Example: `بحلب` is tagged as `B-city` when it is the city mention.

## 4. Arabic normalization

Apply the same normalization rules consistently to dataset text, model outputs, and gold labels:

- Remove Arabic diacritics.
- Remove tatweel (ـ).
- Normalize alef forms (أ، إ، آ) to ا.

Do not make additional spelling changes that could alter the meaning or the annotated span.

## 5. Out-of-scope messages

Use `out_of_scope` when the main request is unrelated to the Students and Careers Assistant. Do not force an education or career intent onto an unrelated message.

## 6. Quality checks

- Every message must have exactly one intent label.
- Slot values must be present in the original message; do not invent or infer them.
- Slot spans and BIO tags must agree.
- Use the same label names and normalization rules across all data sources.
- Review adapted examples from external datasets and map their annotations to this project schema; do not assume the original labels match directly.
- Keep the test split separate from training, few-shot prompt examples, and tuning from the beginning.

## 7. Dataset split policy

The planned split is approximately 1,100 training messages, 250 development messages, and 300 test messages. Use training data for model training and the permitted few-shot example pool, development data for tuning and prompt selection, and test data only for final evaluation.

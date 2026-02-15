# interview-insights

Help prepare for job interviews by generating tailored questions, talking points, and practice scenarios.

## Usage

Invoke with: `/interview-insights <role or company or topic>`

Examples:
- `/interview-insights Senior Backend Engineer at Stripe`
- `/interview-insights system design`
- `/interview-insights behavioral questions for tech lead`

## Behavior

When invoked, follow these steps:

1. **Parse the input** to identify the target role, company, and/or interview focus area (behavioral, system design, coding, etc.).

2. **Generate a structured prep guide** with the following sections:

### Common Questions
- List 8-10 likely interview questions tailored to the role/company/topic.
- Include a mix of behavioral, technical, and situational questions.

### Talking Points
- Key themes and stories the user should prepare (use the STAR method for behavioral).
- Technical concepts and skills to brush up on.
- Company-specific knowledge to research.

### Practice Scenarios
- 2-3 mock scenarios or case studies relevant to the role.
- For system design roles: a sample design prompt with key discussion points.
- For coding roles: categories of problems to practice with example topics.

### Questions to Ask the Interviewer
- 5-7 thoughtful questions to ask, tailored to the role and company.

3. **Tailor the output**:
   - If a specific company is mentioned, include company-specific context (values, products, tech stack if known).
   - If a specific interview type is mentioned (e.g., "system design"), focus the guide on that area.
   - If no specifics are given, provide a general well-rounded prep guide.

4. **Format** the output in clean, scannable markdown with headers and bullet points.

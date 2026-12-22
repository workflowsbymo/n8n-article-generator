# Article Generator (n8n)

An n8n workflow that turns a keyword into a researched, illustrated article draft in Google Docs. It searches the web for the top-ranking articles on the topic and builds an outline from what they cover. Then it writes the article **one section at a time**, makes an illustration for each section, puts everything into a formatted Google Doc with a Sources list, and emails the link.

![Workflow canvas, part 1](images/1a-canvas-left.png)
![Workflow canvas, part 2](images/1b-canvas-right.png)

## The problem

A good long-form article means hours of research, outlining, writing, finding images and formatting. Asking an AI for a whole article in one go is fast but weak. The text is generic, the facts are often unsourced or invented, and long outputs lose structure. A content team needs a draft that's researched, structured, sourced and ready to edit.

## What it does

1. Fill in a form: **keyword**, **email** and **number of sections**.
2. The workflow researches the keyword on the web, builds an outline, and writes and illustrates each section.
3. You get an email with a link to a formatted Google Doc. It has the title, sections with headings, an image per section, inline source links and a Sources list at the end.

The draft is meant for a human to review and edit before publishing. The email says so.

![The form](images/2-form-filled.png)

## How it works

1. **n8n Form Trigger:** keyword, email, max_sections.
2. **Research top articles** (OpenAI with web search): finds 4–5 top-ranking articles and returns each one's URL, outline and 2–3 specific facts, each with the page it came from.
3. **Build outline** (OpenAI): merges the research into one outline: a title, then sections from introduction to conclusion, each with its notes and allowed facts.
4. **Check outline** (Code): checks the AI's work before anything is written (see below).
5. **One item per section** (Split Out) → **Safety limit** (max 10): each section becomes its own item. This is what lets the article be written section by section.
6. **Write section** (OpenAI): writes ONE section in HTML, using only the facts given for it, with a source link after each fact.
7. **Image idea** → **Generate image** (OpenAI): describes one scene for the section, then draws it as a pen illustration. It retries automatically if the image service times out.
8. **Upload image** → **Share image** (Google Drive): stores each image and makes it viewable by link.
9. **Section + image** (Code) → **Collect sections** (Aggregate) → **Build doc** (Code): puts the sections back in order and assembles the HTML, adding the Sources list.
10. **Create Google Doc** (HTTP Request to the Google Drive API): uploads the HTML and converts it into a real, formatted Google Doc in one step.
11. **Send link** (Gmail): emails the Doc link.

![Outline after the check](images/3-check-outline-output.png)
![One section written](images/4-write-section-output.png)

### Why code checks the AI

AI research can go wrong in ways that look fine on the surface, so the **Check outline** Code node checks three things before any writing starts:

- **Is the research actually about the keyword?** In testing, a nonsense keyword ("zqxv plorbnik 88") still produced a full article from unrelated web pages. Now the code checks that at least 2 of the researched articles mention the keyword's main words. If they don't, the run stops with a clear error, and no Doc or email is created.
- **Is every fact sourced?** Facts without a real `http` link are dropped, so the writer can only use sourced facts.
- **Does the Sources list include everything cited?** The list is built from the on-topic research articles *plus* every URL the sections cite. An earlier version missed a cited report.

The writer prompt also forbids any number or claim that isn't in the provided facts.

## Test results

**Full run:** keyword "how small businesses use AI automation", 4 sections.

| Check | Result |
| --- | --- |
| Email with Doc link arrives | Yes |
| Doc in the "Articles" folder, properly formatted (headings and paragraphs, not raw HTML) | Yes |
| Exactly 4 sections, in order (introduction first, conclusion last) | Yes |
| An image inside the Doc for each section | Yes, all 4 |
| Sources list with real, working URLs | Yes, all 4 open |
| Fact check: 3 specific claims checked against their source pages | 3 of 3 found |
| Run time and cost | About 4m 45s, about $0.23 in AI usage |

The 3 claims checked:
- AI use up 18% on 2024, and more than doubled since 2023: found in the US Chamber of Commerce 2025 report.
- 2025 firms reached 10% AI adoption in six months, against over six years for 2019 firms: found in JPMorgan Chase Institute research.
- One in four small businesses write their own code using AI: found in the US Chamber 2026 report.

![The finished Google Doc](images/6-doc-top-with-image.png)
![The images](images/5-article-images-folder.png)
![The email](images/8-email-with-doc-link.png)

**Nonsense keyword:** "zqxv plorbnik 88". It stopped at Check outline with *Research found nothing about "zqxv plorbnik 88" (0 on-topic articles). No article written.* No Doc, no images and no email were created.

![Nonsense keyword stopped](images/10-test-2-check-outline-error.png)

**Sources fix:** re-run up to Check outline with the same keyword. 3 of 4 researched articles were on topic, and all 6 citations (4 different links) appeared in the Sources list.

![Sources list in the Doc](images/7-doc-sources.png)

*This Sources screenshot is from the full run before the Sources fix, so one cited report is missing from it. The fix is shown in the Check outline output above.*

![Executions](images/9-executions.png)

### Known limits

- **Section length:** in the full run, sections came out shorter than asked (132, 93, 212 and 157 words; 595 in total). The prompt now asks for 250–350 words, but that change hasn't been tested in a full run yet.
- **Image timeouts:** the first full run failed when one image took over 120 seconds. Automatic retries (3 tries, 5 seconds apart) were added afterwards and haven't been needed in a test yet.
- Research quality depends on what web search finds. A human should always review the draft before publishing.

## Set it up yourself

1. In Google Drive, create two folders: **Articles** and **Article Images**.
2. In n8n, choose **Workflows → Import from File** and select `workflow.json`.
3. Connect your own **OpenAI**, **Google Drive** and **Gmail** credentials. The OpenAI model must support web search for the research step.
4. In **Upload image**, pick your "Article Images" folder.
5. In **Build doc**, replace `YOUR_ARTICLES_FOLDER_ID` with your "Articles" folder's ID (the last part of its URL).
6. In **Create Google Doc**, choose your Google Drive credential.
7. Open the form's test URL, run one keyword with 2–4 sections, check the Doc, then activate. Every form submission costs AI credit, so don't share the form link publicly.

## Built with

n8n Cloud · OpenAI (gpt-4o-mini with web search, image generation) · Google Drive API · Google Docs · Gmail · JavaScript (Code nodes)

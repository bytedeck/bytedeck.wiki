**Submission Questions** let a quest ask for exactly the answers you want, instead of hoping a student's comment covers them. Each question you add becomes its own answer field on the quest's submission form: a one-line text box, a full rich-text editor, or a file upload, shown to students in your order above the usual comment box.

Everything below is staff work: students only ever meet questions while completing a quest. Solutions and marker notes exist for the person marking, and students never see them.

***

## How questions fit into a quest

Without questions, submitting a quest means writing one comment, with files attached to it if the student chooses. Questions do not replace any of that: the comment box and its attachments stay. Questions add structure above it, and when the student submits, each answer comes back beside the question it answers, with your solution right there for comparison.

A question is one of three types:

* **Short Answer**: a single line of text, up to 200 characters. Good for a definition, a link, or one precise fact.
* **Long Answer**: a full rich-text response, using the same editor as the comment box, so formatting, images and links all work.
* **File Upload**: one file, and you choose what kind is allowed: **Image**, **Video**, **Audio**, **Image or Video**, or **All**. A response file can be up to 16 MB.

Each question is either **required** (the quest cannot be submitted until it is answered) or optional (marked *(optional)* on the form, and can be left blank).

***

## Adding questions to a quest

The **Manage Questions** button lives in two places: in the button row at the top of the [[quest's edit form|Quest-Creation]], and on the **Submission Questions** panel of the quest's own page.

![The Manage Questions button at the top of the quest edit form](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/01-quest-form-button.png)

![The Submission Questions panel on a quest's page](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/02-quest-detail-button.png)

Either one opens the quest's **Questions** page. On a quest that has none yet, it explains the types and waits:

![The Questions page of a quest with no questions yet](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/03-questions-empty.png)

### Creating a question

1. Click the button for the type you want: **Short Answer**, **Long Answer** or **File Upload**.

2. Write the **Instructions**. This is what the student sees, so put the actual prompt or problem statement here. The full editor is available, so instructions can include images, links and formatting.

3. Decide whether the question is **Required**. It starts ticked; untick it to make the question optional.

4. Give the marker something to compare against, if you want to:

   * **Solution text** (text questions) or a **Solution file** (file questions): an ideal or example answer, shown to the marker right beside the student's answer.
   * **Marker notes**: anything else the person marking should know, such as what counts as an acceptable answer.

   ![The Create Short Answer Question form, filled in](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/04-create-short-answer.png)

5. For a **File Upload** question, pick the **Allowed file type**. The legend on the form lists exactly which file formats each choice accepts, so you can check before committing to one.

   ![The Create File Upload Question form, with a solution file and an allowed file type](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/05-create-file-upload.png)

6. Click **Create**.

> **Note:** Solutions and marker notes are staff-only. Students never see them: not while answering, and not after marking.

> **Note:** A question's type is fixed once it is created. To turn a short answer into a long answer, delete it and create a new one.

### The question list: reorder, edit, delete

Once a quest has questions, the Questions page lists them with their type, instructions, whether they are required, and their solution and marker notes:

![The Questions page listing a short answer, a long answer and a file upload](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/06-question-list.png)

* The **arrows** move a question up or down. Students see questions in this order, numbered from the top.
* The **pencil** opens the question for editing.
* The **trash button** deletes it, after a confirmation. Deleting a question keeps any answers students have already submitted; on those submissions the answer stays, labelled as belonging to a deleted question.

***

## What students see

The submission form gains one numbered answer field per question, in your order, above the usual comment box. Required questions must be answered before the quest can be submitted; optional ones are marked *(optional)*:

![A student's submission form with a short answer, a long answer and a file upload](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/07-submission-form.png)

**Short answers** are a single line, capped at 200 characters. A live counter under the box shows how much room is used, and the box simply stops accepting keystrokes when it is full, rather than complaining afterwards:

![The character counter under a short answer](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/08-short-counter.png)

**Long answers** use the same rich-text editor as the comment box, so students can format their response and include images and links.

**File uploads** say what they accept right under the field, and hovering the info icon lists the exact file formats. A file of the wrong type, or over 16 MB, is refused with a message saying why, so the student can pick a different file rather than wonder what happened.

### Answers save with the student's draft

Students do not lose work in progress. Answers are saved with their draft as they work: text as they type, and any chosen files too. A saved file shows a note under its field, and the field itself empties, because the file no longer needs re-choosing:

![The note confirming a file was saved with the draft](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/09-draft-file-saved.png)

Leaving the quest and coming back later restores all of it: text answers are filled back in, and saved files are still attached. Choosing a new file for the same question replaces the saved one.

> **Note:** If submitting bounces the student back (a required answer was left blank, or you changed the quest's questions while their page was open), the files they chose are kept. Nothing needs choosing twice.

***

## Marking answers

When a student submits, their answers appear with the submission, each beside the question it answers. Whatever you gave the marker (solution text, a solution file, marker notes) is shown under the question, so comparing is one glance, not a hunt through the quest's settings:

![A submitted quest's answers beside the questions' solutions and marker notes](https://raw.githubusercontent.com/bytedeck/bytedeck/pr-assets/wiki/images/submission-questions/10-marking-answers.png)

Uploaded files are shown as the browser can show them: images are displayed in place, video and audio get a player, and every file also has a link that opens the original. Any other kind of file is the link alone.

Students see the same table on their own submission, headed **Your answer**, without the solutions or marker notes.

***

## Questions travel with the quest

* **Copying a quest** copies its questions too, so the copy asks the same things.
* **Sharing a quest to the [[Shared Library|Library]]** carries its submission questions, and importing it brings them along. See [[Library]] for everything that travels with a quest.

> **Note:** A question's solution and marker notes are part of the question, so they travel too. Like Instructor Notes, they are readable by staff on every deck that imports the quest, so check them before you share.

***

If you hit something that is not covered here, please say so in the [discussion forum](https://github.com/bytedeck/bytedeck/discussions) (a free GitHub account is needed to post) or [open an issue](https://github.com/bytedeck/bytedeck/issues).
